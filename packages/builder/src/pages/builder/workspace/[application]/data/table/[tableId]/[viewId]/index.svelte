<script lang="ts">
  import {
    viewsV2,
    rowActions,
    dataEnvironmentStore,
    dataAPI,
    tables,
    workspaceDeploymentStore,
  } from "@/stores/builder"
  import { gridClipboard } from "@budibase/frontend-core"
  import { admin, themeStore, aiStore } from "@/stores/portal"
  import { Grid } from "@budibase/frontend-core"
  import { notifications } from "@budibase/bbui"
  import GridCreateEditRowModal from "@/components/backend/DataTable/modals/grid/GridCreateEditRowModal.svelte"
  import GridFilterButton from "@/components/backend/DataTable/buttons/grid/GridFilterButton.svelte"
  import GridManageAccessButton from "@/components/backend/DataTable/buttons/grid/GridManageAccessButton.svelte"
  import GridSortButton from "@/components/backend/DataTable/buttons/grid/GridSortButton.svelte"
  import GridColumnsSettingButton from "@/components/backend/DataTable/buttons/grid/GridColumnsSettingButton.svelte"
  import GridSizeButton from "@/components/backend/DataTable/buttons/grid/GridSizeButton.svelte"
  import GridGenerateButton from "@/components/backend/DataTable/buttons/grid/GridGenerateButton.svelte"
  import GridScreensButton from "@/components/backend/DataTable/buttons/grid/GridScreensButton.svelte"
  import GridRowActionsButton from "@/components/backend/DataTable/buttons/grid/GridRowActionsButton.svelte"
  import GridViewCalculationButton from "@/components/backend/DataTable/buttons/grid/GridViewCalculationButton.svelte"
  import GridDevProdSwitcher from "@/components/backend/DataTable/buttons/grid/GridDevProdSwitcher.svelte"
  import { ViewV2Type, DataEnvironmentMode, type Row } from "@budibase/types"
  import GridDevWarning from "@/components/backend/DataTable/alert/grid/GridDevWarning.svelte"
  import { DB_TYPE_EXTERNAL } from "@/constants/backend"
  import ProductionBlankState from "@/components/backend/DataTable/blankstates/ProductionBlankState.svelte"
  import { publishTableToProduction } from "@/utils/publishTableToProduction"
  import { onDestroy, onMount } from "svelte"
  import { get } from "svelte/store"

  let generateButton: GridGenerateButton
  let missingProductionDefinition = false
  let previousTableId: string | undefined
  let tablePublishing = false
  let prodRefreshKey = 0

  let hasMounted = false
  let initialSortColumn: string | null | undefined = undefined
  let initialSortOrder: string | undefined = undefined
  let initialFilter: any = undefined
  let gridSortUnsubscribe: (() => void) | null = null
  let gridFilterUnsubscribe: (() => void) | null = null
  let gridContext: any = null

  const setGridContext = (ctx: any) => {
    gridContext = ctx
  }

  $: view = $viewsV2.selected
  $: calculation = view?.type === ViewV2Type.CALCULATION
  $: id = view?.id!
  $: tableId = view?.tableId
  $: datasource = {
    type: "viewV2",
    id,
    tableId,
  }
  $: isInternal = $tables.selected?.sourceType !== DB_TYPE_EXTERNAL
  $: buttons = makeRowActionButtons($rowActions[id])
  $: rowActions.refreshRowActions(id)
  $: currentTheme = $themeStore?.theme
  $: darkMode = !currentTheme.includes("light")
  $: canSwitchToProduction = isInternal
  $: isProductionMode =
    $dataEnvironmentStore.mode === DataEnvironmentMode.PRODUCTION
  $: isDeployed =
    isInternal && tableId
      ? $workspaceDeploymentStore.tables[tableId]?.published
      : false
  $: hasProductionData = Boolean(isDeployed)
  $: productionUnavailable =
    isInternal &&
    isProductionMode &&
    (!hasProductionData || missingProductionDefinition)
  $: if (!isProductionMode) {
    missingProductionDefinition = false
  }
  $: if (tableId !== previousTableId) {
    missingProductionDefinition = false
    previousTableId = tableId
  }
  $: externalClipboardData = {
    clipboard: gridClipboard,
    tableId: view?.tableId,
    viewId: id,
    onCopy: (data: any) => {
      gridClipboard.copy(
        data.value,
        data.multiCellCopy,
        data.tableId,
        data.viewId
      )
    },
  }

  const makeRowActionButtons = (actions: any[]) => {
    return (actions || []).map(action => ({
      text: action.name,
      onClick: async (row: Row) => {
        await rowActions.trigger(id, action.id, row._id!)
        notifications.success("Row action triggered successfully")
      },
    }))
  }

  const handleGridViewUpdate = async (e: any) => {
    viewsV2.replaceView(id, e.detail)
  }

  const handleDefinitionMissing = () => {
    if (isProductionMode) {
      missingProductionDefinition = true
    }
  }

  const publishProductionTable = async (seedProductionTables: boolean) => {
    if (tablePublishing || !tableId) {
      return
    }
    tablePublishing = true
    const label = seedProductionTables
      ? "Error seeding and publishing table"
      : "Error publishing table"
    try {
      await publishTableToProduction(tableId, seedProductionTables)
      prodRefreshKey += 1
      missingProductionDefinition = false
      notifications.success("Table published to production")
    } catch (error: any) {
      notifications.error(error?.message || label)
    }
    tablePublishing = false
  }

  const normaliseSortOrder = (value: string | null): string | null => {
    if (value === "ascending" || value === "descending") {
      return value
    }
    if (value === "asc") {
      return "ascending"
    }
    if (value === "desc") {
      return "descending"
    }
    return null
  }

  const readUrlState = () => {
    if (typeof window === "undefined") {
      return {
        sort: null as string | null,
        order: null as string | null,
      }
    }
    const params = new URLSearchParams(window.location.search)
    const sort = params.get("sort")
    const order = normaliseSortOrder(params.get("order"))
    return { sort, order }
  }

  const writeUrlState = () => {
    if (!hasMounted || !gridContext || typeof window === "undefined") {
      return
    }

    const params = new URLSearchParams(window.location.search)
    const $sort = get(gridContext.sort)

    if (!$sort) {
      return
    }

    const sortColumn = $sort.column
    const sortOrder = $sort.order

    if (!sortColumn) {
      params.delete("sort")
      params.delete("order")
    } else {
      params.set("sort", sortColumn)
      params.set("order", sortOrder)
    }

    const query = params.toString()
    const next = `${window.location.pathname}${query ? `?${query}` : ""}`
    history.replaceState({}, "", next)
  }

  const getFilterStorageKey = () => {
    return `budibase-view-filter-${id}`
  }

  const readFilterState = () => {
    if (typeof window === "undefined" || !id) {
      return undefined
    }
    try {
      const key = getFilterStorageKey()
      const stored = localStorage.getItem(key)
      if (stored) {
        return JSON.parse(stored)
      }
    } catch (e) {
      console.error("Failed to read filter state from localStorage", e)
    }
    return undefined
  }

  const writeFilterState = (filter: any) => {
    if (typeof window === "undefined" || !id) {
      return
    }
    try {
      const key = getFilterStorageKey()
      if (filter && Object.keys(filter).length > 0) {
        localStorage.setItem(key, JSON.stringify(filter))
      } else {
        localStorage.removeItem(key)
      }
    } catch (e) {
      console.error("Failed to write filter state to localStorage", e)
    }
  }

  const syncGridState = () => {
    if (!gridContext) {
      return
    }

    gridSortUnsubscribe?.()
    gridSortUnsubscribe = null
    gridFilterUnsubscribe?.()
    gridFilterUnsubscribe = null

    if (gridContext.sort?.subscribe) {
      gridSortUnsubscribe = gridContext.sort.subscribe(() => {
        writeUrlState()
      })
    }

    if (gridContext.filter?.subscribe) {
      gridFilterUnsubscribe = gridContext.filter.subscribe(($filter) => {
        writeFilterState($filter)
      })
    }
  }

  $: if (gridContext && hasMounted) {
    syncGridState()
  }

  onMount(() => {
    const { sort, order } = readUrlState()
    if (sort) {
      initialSortColumn = sort
    }
    if (order) {
      initialSortOrder = order
    }

    initialFilter = readFilterState()

    hasMounted = true
  })

  onDestroy(() => {
    gridSortUnsubscribe?.()
    gridFilterUnsubscribe?.()
  })
</script>

{#key `${$dataEnvironmentStore.mode}-${prodRefreshKey}`}
  <div class="grid-blank-wrapper">
    <Grid
      API={$dataAPI}
      {darkMode}
      {datasource}
      {buttons}
      allowAddRows
      allowDeleteRows
      aiEnabled={$aiStore.aiEnabled}
      showAvatars={false}
      externalClipboard={externalClipboardData}
      initialFilter={initialFilter}
      initialSortColumn={initialSortColumn}
      initialSortOrder={initialSortOrder}
      on:updatedatasource={handleGridViewUpdate}
      on:definitionMissing={handleDefinitionMissing}
      on:gridready={(e) => setGridContext(e.detail)}
      isCloud={$admin.cloud}
      buttonsCollapsed
    >
      <svelte:fragment slot="controls">
        {#if !isProductionMode}
          <GridManageAccessButton />
          {#if calculation}
            <GridViewCalculationButton />
          {/if}
          <GridFilterButton />
          <GridSortButton />
          <GridSizeButton />
          {#if !calculation}
            <GridColumnsSettingButton />
            <GridRowActionsButton />
            <GridScreensButton on:generate={() => generateButton?.show()} />
          {/if}
          <GridGenerateButton bind:this={generateButton} />
        {/if}
      </svelte:fragment>
      <svelte:fragment slot="controls-right">
        <GridDevProdSwitcher />
      </svelte:fragment>
      <GridCreateEditRowModal />
      {#if !isProductionMode && canSwitchToProduction}
        <GridDevWarning />
      {/if}
    </Grid>
    {#if productionUnavailable}
      <ProductionBlankState
        publishing={tablePublishing}
        canSeed={isInternal}
        on:publish={() => publishProductionTable(false)}
        on:seedPublish={() => publishProductionTable(true)}
      />
    {/if}
  </div>
{/key}

<style>
  .grid-blank-wrapper {
    position: relative;
    display: flex;
    flex-direction: column;
    min-height: 0;
    flex: 1 1 auto;
  }
</style>

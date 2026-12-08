<script>
  import Header from './Header.svelte';
  import Button from '~components/Button';
  import InputMultiple from '~components/InputMultiple';
  import Checkbox from '~components/Checkbox';
  import Select from '~components/Select';
  import {
    modals,
    alerts,
    uiColumns,
    paths,
    darkMode,
    switchSpeedColors,
    timeConfig,
    tableHeaderConfig,
    diskUsage,
  } from '~helpers/stores';
  import { orderable } from '~helpers/actions';
  import { PATH_VALIDATION_REGEX } from '~helpers/constants/paths';

  const newColumns = structuredClone($uiColumns);
  let newPaths = [...$paths];
  let newSwitchSpeedColors = $switchSpeedColors;
  let newTimeConfig = $timeConfig;
  let newTableHeaderConfig = $tableHeaderConfig;
  const configuredDarkMode = darkMode.configuredValue;
  let newDarkMode = $configuredDarkMode;
  let newDiskUsage = $diskUsage;

  const darkModeOptions = [
    { label: '自动', value: 'auto' },
    { label: '开启', value: 'enabled' },
    { label: '关闭', value: 'disabled' },
  ];

  const handleSubmit = () => {
    try {
      uiColumns.set(newColumns);
      paths.set(newPaths);
      switchSpeedColors.set(newSwitchSpeedColors);
      timeConfig.set(newTimeConfig);
      tableHeaderConfig.set(newTableHeaderConfig);
      darkMode.set(newDarkMode);
      diskUsage.set(newDiskUsage);
      alerts.add('Succesfully saved user interface settings');
    } catch (e) {
      console.error(e);
      alerts.add(
        'Failed saving user interface settings, please try again',
        'negative'
      );
    }
  };

  const handleColumnDrop = (sorting) => {
    newColumns.sort((a, b) => sorting.indexOf(a.id) - sorting.indexOf(b.id));
  };
</script>

<form on:submit|preventDefault={handleSubmit}>
  <Header text="Color scheme" />
  <div class="list">
    <Select
      options={darkModeOptions}
      on:change={(event) => (newDarkMode = event.detail)}
      value={newDarkMode}
      direction="below"
      label="深色模式"
    />
  </div>

  <div class="list">
    <Checkbox
      label="交换速度配色"
      hint="This will switch the upload and download colors. Originally green for download and blue for upload."
      bind:checked={newSwitchSpeedColors}
    />
  </div>

  <Header text="Format" />
  <div class="list">
    <Checkbox
      label="24 小时制"
      hint="Will represent time with 24 hours if enabled and 12 hours if disabled"
      bind:checked={newTimeConfig}
    />
  </div>

  <div class="list">
    <Checkbox
      label="表头溢出文字换行"
      hint="Will wrap text in header columns when enabled"
      bind:checked={newTableHeaderConfig}
    />
  </div>

  <Header text="Common paths" />
  <p class="hint">
    这些路径会出现在放大镜中供你选择。
  </p>
  <InputMultiple
    bind:values={newPaths}
    pattern={PATH_VALIDATION_REGEX}
    validationMessage="Path must be an absolute path."
  />

  <div class="list">
    <Checkbox
      label="显示磁盘占用"
      hint="Shows disk usage in the sidepanel based on the common paths"
      bind:checked={newDiskUsage}
    />
  </div>

  <Header text="Torrent Columns" />
  <div class="list">
    {#each Object.values(newColumns) as column (column.id)}
      <div
        class="column"
        draggable="true"
        use:orderable={handleColumnDrop}
        id={column.id}
      >
        <span>{uiColumns.getColumnLabel(column.id)}</span>
        <Checkbox bind:checked={column.enabled} label="开启" />
      </div>
    {/each}
  </div>

  <div class="buttons">
    <Button type="button" priority="tertiary" on:click={modals.close}>
      取消
    </Button>
    <Button type="submit" priority="primary">保存设置</Button>
  </div>
</form>

<style>
  form {
    min-height: 100%;
    display: flex;
    flex-direction: column;
    line-height: 1;
    color: var(--color-modal-text);
  }

  form :global(.checkbox) :global(.indicator) {
    background: var(--color-checkbox-background-dark);
    border-color: var(--color-checkbox-border-dark);
  }

  .buttons {
    flex-grow: 1;
    align-items: flex-end;
    display: flex;
    justify-content: flex-end;
    gap: 10px;
  }

  .list {
    margin-bottom: 15px;
    border-radius: 3px;
    overflow: hidden;
  }

  .column {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--color-modal-user-interface-column-background);
    border: 1px solid var(--color-modal-user-interface-column-border);
    cursor: move;
    height: 30px;
    padding: 0 5px;
    font-size: 13px;
  }

  .hint {
    font-size: 12px;
    line-height: 1.5;
    margin-bottom: 8px;
  }
</style>

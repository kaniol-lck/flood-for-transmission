<script>
  import { paths, modals, contextMenu } from '~helpers/stores';
  import { Settings } from '~components/Modal';

  export let onPathSelect;
  export let onItemClick;

  function onFallbackClick() {
    modals.open({
      component: Settings,
      large: true,
      props: { activePageId: 'user-interface' },
    });
    contextMenu.close();
  }
</script>

{#if $paths.length}
  {#each $paths as path (path)}
    <li on:click={onItemClick(onPathSelect, [path])}>{path}</li>
  {/each}
{:else}
  <li on:click={onFallbackClick}>
    尚未配置常用路径，点击此处添加。
  </li>
{/if}

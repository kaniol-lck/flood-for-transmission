<script>
  import PriorityIndicator from '~components/PriorityIndicator';

  export let onItemClick;
  export let prio;
  export let onStart;
  export let onStartNow;
  export let onStop;
  export let onRemove;
  export let onVerify;
  export let onCopyMagnetLink;
  export let onAsk;
  export let onLabels;
  export let onLocation;
  export let onPrio;

  let priorityIndicator;

  const clickOnPriorityIndicator = () => {
    priorityIndicator.$capture_state().element.click();
  };
</script>

<li on:click={(...args) => onItemClick(onStart, args)}>开始</li>
<li on:click={(...args) => onItemClick(onStartNow, args)}>立即开始</li>
<li on:click={(...args) => onItemClick(onStop, args)}>停止</li>
<li on:click={(...args) => onItemClick(onRemove, args)}>删除</li>
<li on:click={(...args) => onItemClick(onVerify, args)}>校验本地数据</li>
<li on:click={(...args) => onItemClick(onCopyMagnetLink, args)}>
  复制磁力链接
</li>
<li on:click={(...args) => onItemClick(onAsk, args)}>
  向 Tracker 索取更多 Peer
</li>
<hr />
<li on:click={(...args) => onItemClick(onLabels, args)}>设置标签</li>
<li on:click={(...args) => onItemClick(onLocation, args)}>设置位置</li>
<hr />
<li on:click={clickOnPriorityIndicator}>
  优先级
  <PriorityIndicator
    bind:this={priorityIndicator}
    value={prio}
    on:click={(event, ...args) => {
      onItemClick(onPrio, [event, ...args], { shouldClose: false });
      prio = event.detail;
    }}
  />
</li>

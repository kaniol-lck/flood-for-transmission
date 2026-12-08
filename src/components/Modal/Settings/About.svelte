<script>
  import Header from './Header.svelte';
</script>

<Header text="Flood Transmission" />
<p>
  Flood for Transmission is an alternative Web UI for Transmission. It's a
  frontend web app that doesn't require any extra service running to communicate
  with Transmission. Even though it's a work-in-progress, it's definitely good
  enough to use.
</p>
<p>
  Flood for Transmission 是以下项目的克隆：
  <a href="https://github.com/Flood-UI/flood" target="_blank">Flood</a>, which
  is originally build for rTorrent. All design and feature credit goes out to
  the creators of that. The code however is not a copy at all, it's been build
  from the ground up to make it work with Transmission.
</p>

<Header text="Feedback" />
<p>
  如果遇到具体问题或缺陷，请提交
  <a
    href="https://github.com/johman10/flood-for-transmission/issues/new"
    target="_blank">GitHub 议题</a
  >。也欢迎用同样方式提出功能建议。
</p>

<style>
  p {
    color: var(--color-modal-text);
    font-size: 14px;
    margin-bottom: 15px;
  }

  a {
    color: var(--color-modal-link);
    text-decoration: none;
  }
</style>

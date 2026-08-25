<script lang="ts">
  const status = "Markdown storage mode";
</script>

<svelte:head>
  <title>Just Kanban</title>
</svelte:head>

<main class="shell">
  <section class="hero" aria-labelledby="app-title">
    <p class="eyebrow">LOCAL-FIRST TASKS</p>
    <h1 id="app-title">Just Kanban</h1>
    <p class="intro">A focused place to move daily work from backlog to done.</p>

    <div class="status-card" aria-live="polite">
      <span class="status-dot ready"></span>
      <div>
        <strong>{status}</strong>
        <small>Tasks will live as Markdown files under the project tickets directory.</small>
      </div>
    </div>
  </section>

  <section class="columns" aria-label="Kanban columns">
    {#each ["Backlog", "Today", "Doing", "Done"] as column, index}
      <article class="column">
        <div class="column-heading">
          <span class="column-index">0{index + 1}</span>
          <h2>{column}</h2>
        </div>
        <p>{index === 0 ? "Capture something worth doing." : "Ready for the next task."}</p>
      </article>
    {/each}
  </section>
</main>

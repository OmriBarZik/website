<script lang="ts">
  interface Post {
    href: string;
    title: string;
    description: string;
    topic: string;
    topicClass: string;
    readingTime: string;
    date: string;
  }
  interface Props {
    posts: Post[];
    topics: string[];
  }
  let { posts, topics }: Props = $props();

  let active = $state('all');
  let query = $state('');

  const visible = $derived(
    posts.filter((p) => {
      if (active !== 'all' && p.topic !== active) return false;
      const q = query.trim().toLowerCase();
      if (!q) return true;
      return `${p.title} ${p.description} ${p.topic}`.toLowerCase().includes(q);
    }),
  );
</script>

<div class="tools">
  <label class="search">
    <span class="sr-only">Search posts</span>
    <svg
      width="16"
      height="16"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      aria-hidden="true"
    >
      <circle cx="11" cy="11" r="7"></circle>
      <path d="m20 20-3.5-3.5"></path>
    </svg>
    <input
      id="post-search"
      type="search"
      placeholder="Search posts"
      autocomplete="off"
      bind:value={query}
    />
  </label>
  <div class="filters" role="group" aria-label="Filter by topic">
    <button
      class="chip"
      class:active={active === 'all'}
      type="button"
      aria-pressed={active === 'all'}
      onclick={() => (active = 'all')}
    >
      All
    </button>
    {#each topics as t (t)}
      <button
        class="chip"
        class:active={active === t}
        type="button"
        aria-pressed={active === t}
        onclick={() => (active = t)}
      >
        {t}
      </button>
    {/each}
  </div>
</div>

<div class="index-list">
  {#each visible as post (post.href)}
    <a class="post-row" href={post.href}>
      <span class="date">{post.date}</span>
      <span>
        <span class="pt">{post.title}</span>
        <span class="pmeta">
          <span class="tag {post.topicClass}">{post.topic}</span>
          <span class="t">{post.readingTime}</span>
        </span>
      </span>
    </a>
  {:else}
    <p class="empty">No posts match “{query}”.</p>
  {/each}
</div>

<style>
  .tools {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-150);
    margin-bottom: var(--space-200);
  }

  .search {
    flex: 1 1 260px;
    max-width: 420px;
    display: flex;
    align-items: center;
    gap: var(--space-100);
    padding: 0 var(--space-150);
    height: 40px;
    border: 1px solid var(--border);
    border-radius: var(--radius-pill);
    background: var(--surface-raised);
    color: var(--text-muted);
  }

  .search:focus-within {
    border-color: var(--primary);
  }

  .search input {
    flex: 1;
    min-width: 0;
    border: 0;
    background: none;
    outline: none;
    font-family: var(--label);
    font-size: 15px;
    color: var(--text-body);
  }

  .search input::placeholder {
    color: var(--text-muted);
  }

  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }

  .filters {
    display: flex;
    gap: var(--space-100);
    flex-wrap: wrap;
  }

  .chip {
    font-family: var(--label);
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    padding: var(--space-100) var(--space-200);
    border-radius: var(--radius-pill);
    border: 1px solid var(--border);
    background: var(--surface);
    color: var(--text-soft);
    transition:
      color var(--duration-normal) var(--ease),
      border-color var(--duration-normal) var(--ease),
      background var(--duration-normal) var(--ease);
  }

  .chip:hover {
    color: var(--text-body);
    border-color: var(--text-body);
  }

  .chip.active {
    background: var(--text-heading);
    border-color: var(--text-heading);
    color: var(--surface);
  }

  .index-list {
    border-top: 1px solid var(--border);
  }

  .post-row {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: var(--space-300);
    align-items: baseline;
    padding: var(--space-250) 0;
    border-bottom: 1px solid var(--border);
  }

  .post-row:hover .pt {
    color: var(--primary);
  }

  .post-row .date {
    font-family: var(--mono);
    font-size: 13px;
    color: var(--text-muted);
    white-space: nowrap;
  }

  .post-row .pt {
    display: block;
    font-family: var(--label);
    font-weight: 600;
    font-size: 20px;
    line-height: 1.3;
    letter-spacing: -0.01em;
    transition: color var(--duration-normal) var(--ease);
  }

  .post-row .pmeta {
    display: flex;
    gap: var(--space-150);
    align-items: center;
    margin-top: var(--space-100);
  }

  .post-row .pmeta .tag {
    font-size: 11px;
    padding: 2px var(--space-100);
  }

  .post-row .pmeta .t {
    font-family: var(--mono);
    font-size: 12px;
    color: var(--text-muted);
    white-space: nowrap;
  }

  .empty {
    color: var(--text-muted);
    font-family: var(--label);
    font-size: 15px;
    padding: var(--space-300) 0;
    margin: 0;
  }

  @media (width <= 720px) {
    .post-row {
      grid-template-columns: 1fr;
      gap: var(--space-50);
    }

    .search {
      max-width: none;
    }
  }
</style>

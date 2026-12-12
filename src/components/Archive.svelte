<script lang="ts">
  interface Post {
    href: string;
    title: string;
    description: string;
    topic: string;
    topicClass: string;
    readingTime: string;
    month: string;
    day: string;
  }
  interface Props {
    posts: Post[];
    topics: { label: string; topicClass: string }[];
  }
  let { posts, topics }: Props = $props();

  let active = $state('All');

  const cards = $derived(
    [{ label: 'All', topicClass: '' }, ...topics].map((t) => {
      const list =
        t.label === 'All' ? posts : posts.filter((p) => p.topic === t.label);
      return {
        ...t,
        count: list.length,
        latest: list[0] ? `${list[0].month.split(' ')[0]} ${list[0].day}` : '—',
      };
    }),
  );

  const groups = $derived.by(() => {
    const list =
      active === 'All' ? posts : posts.filter((p) => p.topic === active);
    const out: { month: string; items: Post[] }[] = [];
    for (const p of list) {
      const last = out[out.length - 1];
      if (last && last.month === p.month) last.items.push(p);
      else out.push({ month: p.month, items: [p] });
    }
    return out;
  });
</script>

<div class="cards" role="group" aria-label="Choose a topic">
  {#each cards as c (c.label)}
    <button
      type="button"
      class="card {c.topicClass}"
      class:on={active === c.label}
      aria-pressed={active === c.label}
      onclick={() => (active = c.label)}
    >
      <span class="label"><span class="swatch"></span>{c.label}</span>
      <span class="count">{c.count}</span>
      <span class="latest">Latest {c.latest}</span>
    </button>
  {/each}
</div>

<div class="list-head">
  <h2>{active === 'All' ? 'All posts' : active}</h2>
  <span>Newest first</span>
</div>

{#each groups as g (g.month)}
  <section class="month">
    <h3>{g.month}</h3>
    <div>
      {#each g.items as p (p.href)}
        <a class="row" href={p.href}>
          <span class="day">{p.day}</span>
          <span>
            <span class="title">{p.title}</span>
            <span class="desc">{p.description}</span>
          </span>
          <span class="meta">
            <span class="tag {p.topicClass}">{p.topic}</span>
            <span class="mins">{p.readingTime}</span>
          </span>
        </a>
      {/each}
    </div>
  </section>
{/each}

<style>
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(min(200px, 100%), 1fr));
    gap: var(--space-150);
  }

  .card {
    display: flex;
    flex-direction: column;
    gap: var(--space-200);
    padding: var(--space-200) var(--space-250);
    min-height: 132px;
    text-align: left;
    border-radius: var(--radius-150);
    border: 1px solid var(--border);
    background: var(--surface);
    color: var(--text-body);
    font-family: var(--label);
    cursor: pointer;
    transition:
      border-color var(--duration-normal) var(--ease),
      background var(--duration-normal) var(--ease);
  }

  .card:hover {
    border-color: var(--text-body);
  }

  .card.on {
    background: var(--text-heading);
    border-color: var(--text-heading);
    color: var(--surface);
  }

  .label {
    display: flex;
    align-items: center;
    gap: var(--space-100);
    font-size: 15px;
    font-weight: 600;
  }

  .swatch {
    width: 8px;
    height: 8px;
    border-radius: var(--radius-full);
    background: currentcolor;
  }

  .card.is-ts .swatch {
    background: var(--topic-ts);
  }

  .card.is-docker .swatch {
    background: var(--topic-docker);
  }

  .card.is-node .swatch {
    background: var(--topic-node);
  }

  .count {
    font-size: 32px;
    font-weight: 600;
    line-height: 1;
    letter-spacing: -0.02em;
  }

  .latest {
    font-family: var(--mono);
    font-size: 12px;
    opacity: 0.75;
  }

  .list-head {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: var(--space-200);
    margin: var(--space-600) 0 var(--space-200);
  }

  .list-head h2 {
    margin: 0;
    font-size: 22px;
    font-weight: 600;
  }

  .list-head span {
    font-family: var(--mono);
    font-size: 12px;
    color: var(--text-muted);
  }

  .month {
    display: grid;
    grid-template-columns: 160px 1fr;
    gap: var(--space-300);
    padding: var(--space-300) 0;
    border-top: 1px solid var(--border);
  }

  .month h3 {
    margin: 0;
    font-family: var(--mono);
    font-size: 13px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0;
  }

  .row {
    display: grid;
    grid-template-columns: 40px 1fr auto;
    gap: var(--space-200);
    align-items: baseline;
    padding: var(--space-150) 0;
  }

  .row:hover .title {
    color: var(--primary);
  }

  .day {
    font-family: var(--mono);
    font-size: 13px;
    color: var(--text-muted);
  }

  .title {
    display: block;
    font-family: var(--label);
    font-weight: 600;
    font-size: 18px;
    line-height: 1.3;
    transition: color var(--duration-normal) var(--ease);
  }

  .desc {
    display: block;
    margin-top: var(--space-50);
    font-size: 16px;
    color: var(--text-soft);
  }

  .meta {
    display: flex;
    align-items: center;
    gap: var(--space-100);
  }

  .meta .tag {
    font-size: 11px;
    padding: 2px var(--space-100);
  }

  .mins {
    font-family: var(--mono);
    font-size: 12px;
    color: var(--text-muted);
    white-space: nowrap;
  }

  @media (width <= 720px) {
    .month {
      grid-template-columns: 1fr;
      gap: var(--space-100);
    }

    .row {
      grid-template-columns: 1fr;
      gap: var(--space-50);
    }
  }
</style>

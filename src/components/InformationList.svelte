<script lang="ts">
  import type { Component } from 'svelte';
  import { FileText, Ellipsis } from '@lucide/svelte';
  import InfoPopover from './InfoPopover.svelte';

  let {
    title = 'Information',
    icon: Icon = FileText,
    entries,
  }: {
    title?: string;
    icon?: Component<{ size?: number; strokeWidth?: number }>;
    entries: {
      label: string;
      value: string | number;
      summary?: 'title' | 'primary' | 'secondary';
    }[];
  } = $props();
  let summary = $derived(
    ['title', 'primary', 'secondary'].flatMap((role) =>
      entries.filter((entry) => entry.summary === role),
    ),
  );
</script>

<div class="information" role="group" aria-label={title}>
  <div class="information-strip">
    <span class="information-icon" aria-hidden="true"
      ><Icon size={18} strokeWidth={1.7} /></span
    >
    <div class="information-summary">
      {#each summary as entry, index}
        <span class="information-entry">
          {#if index > 0}<span class="information-separator" aria-hidden="true"
              >·</span
            >{/if}
          <span
            aria-label={`${entry.label}: ${entry.value}`}
            title={`${entry.label}: ${entry.value}`}>{entry.value}</span
          >
        </span>
      {/each}
    </div>
    <InfoPopover title="More information">
      {#snippet triggerContent()}<Ellipsis size={18} />{/snippet}
      <dl class="information-details">
        {#each entries as entry}
          <div>
            <dt>{entry.label}</dt>
            <dd>{entry.value}</dd>
          </div>
        {/each}
      </dl>
    </InfoPopover>
  </div>
</div>

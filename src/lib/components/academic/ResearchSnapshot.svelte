<script lang="ts">
    import type { ResearchWork } from "$lib/interfaces/academic";

    export let work: ResearchWork[];

    $: firstAuthorPublicationCount = work.filter(({ authorship, status }) => authorship && status !== "Preprint").length;
    $: q1JournalCount = work.filter(({ venueSignals }) => venueSignals?.some(({ label }) => label.includes("Q1"))).length;
    $: icoreAVenueCount = work.filter(({ venueSignals }) => venueSignals?.some(({ label }) => label.includes("ICORE A"))).length;
    $: bestPaperNominationCount = work.filter(({ distinction }) => distinction?.includes("Best Paper")).length;
</script>

<section aria-labelledby="research-snapshot-heading">
    <h2 id="research-snapshot-heading">Research Snapshot</h2>
    <div class="publication-summary" aria-label="Publication highlights">
        <span><strong>{firstAuthorPublicationCount}</strong> first-author publications</span>
        <span><strong>{q1JournalCount}</strong> Q1 journal papers</span>
        <span><strong>{icoreAVenueCount}</strong> ICORE A venue papers</span>
        <span><strong>{bestPaperNominationCount}</strong> best-paper nomination</span>
    </div>
</section>

<style>
    section {
        margin-top: 0.65rem;
        padding: 0.5rem 0 0.6rem;
        border-bottom: 1px solid var(--border);
    }

    h2 {
        margin-bottom: 0.25rem;
        color: var(--accent);
        font-size: 0.66rem;
        font-weight: 700;
        letter-spacing: 0.12em;
        text-transform: uppercase;
    }

    .publication-summary {
        display: flex;
        flex-wrap: wrap;
        gap: 0.25rem 1rem;
        color: var(--muted-strong);
        font-size: 0.73rem;
        font-weight: 600;
    }

    strong {
        color: var(--accent-strong);
        font-size: 0.91rem;
        font-weight: 800;
    }

    @media (max-width: 640px) {
        .publication-summary {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            column-gap: 0.65rem;
        }
    }
</style>

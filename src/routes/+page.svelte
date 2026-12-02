<script lang="ts">
    import HeroSection from "$lib/components/academic/HeroSection.svelte";
    import NewsSection from "$lib/components/academic/NewsSection.svelte";
    import SiteFooter from "$lib/components/academic/SiteFooter.svelte";
    import SiteHeader from "$lib/components/academic/SiteHeader.svelte";
    import ResearchSection from "$lib/components/academic/ResearchSection.svelte";
    import EducationSection from "$lib/components/academic/EducationSection.svelte";
    import ExperienceSection from "$lib/components/academic/ExperienceSection.svelte";
    import LeadershipSection from "$lib/components/academic/LeadershipSection.svelte";
    import { academicExperience, academicLeadership, academicProfile, academicUpdates, education, selectedHonors, selectedResearch } from "$lib/data/academic-profile";
</script>

<svelte:head>
    <title>Asif Azad · AI Research Engineer & Lecturer</title>
    <meta
        name="description"
        content="Asif Azad is an AI research engineer and BRAC University lecturer working on reliable, human-centered multimodal AI for healthcare and other high-stakes settings."
    />
</svelte:head>

<SiteHeader
    name={academicProfile.name}
    cvUrl={academicProfile.cvUrl}
    scholarUrl={academicProfile.scholarUrl}
/>

<main>
    <HeroSection profile={academicProfile} work={selectedResearch} />
    <ResearchSection work={selectedResearch} />
    <NewsSection updates={academicUpdates} />
    <ExperienceSection experience={academicExperience} />
    <EducationSection {education} honors={selectedHonors} />
    <LeadershipSection leadership={academicLeadership} />
</main>

<SiteFooter profile={academicProfile} />

<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import ItemCard from '../ui/ItemCard_Projects.vue';
import TextTitle from '../ui/TextTitle.vue';
import { useI18n } from '../../composables/useI18n';
import tr from '../../locales/tr.json';

const { t } = useI18n();
const projectKeys = Object.keys(tr.projects).filter(key => key !== 'title' && key !== 'techs');

const projectLinks: Record<string, string> = {
    findthem: 'https://findthem.online'
};

const projectList = computed(() => {
    return projectKeys.map(id => ({
        id,
        title: t(`projects.${id}.title`),
        content: t(`projects.${id}.content`),
        techs: t(`projects.${id}.techs`).split(',').map((s: string) => s.trim()),
        link: projectLinks[id] || ''
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('projects.title') }}</TextTitle>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <ItemCard v-for="project in projectList" :key="project.id" v-bind="project" />
            </div>
        </BaseCard>
    </section>
</template>
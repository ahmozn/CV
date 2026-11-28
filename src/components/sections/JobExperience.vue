<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import ItemCard from '../ui/ItemCard_JobExperience.vue';
import { useI18n } from '../../composables/useI18n';
import TextTitle from '../ui/TextTitle.vue';
import tr from '../../locales/tr.json';

const { t } = useI18n();

const experienceKeys = Object.keys(tr.jobExperience).filter(key => key !== 'title');

const experienceList = computed(() => {
    return experienceKeys.map(id => ({
        id,
        title: t(`jobExperience.${id}.title`),
        company: t(`jobExperience.${id}.company`),
        year: t(`jobExperience.${id}.year`),
        content: t(`jobExperience.${id}.content`)
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('jobExperience.title') }}</TextTitle>
            <div class="flex flex-col gap-4">
                <ItemCard v-for="job in experienceList" :key="job.id" v-bind="job" />
            </div>
        </BaseCard>
    </section>
</template>
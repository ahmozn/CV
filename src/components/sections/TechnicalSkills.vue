<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import ItemCard from '../ui/ItemCard_TechnicalSkills.vue';
import { useI18n } from '../../composables/useI18n';
import TextTitle from '../ui/TextTitle.vue';
import tr from '../../locales/tr.json';

const { t } = useI18n();
const skillKeys = Object.keys(tr.technicalSkills).filter(key => key !== 'title');

const skillGroups = computed(() => {
    return skillKeys.map(id => ({
        id,
        title: t(`technicalSkills.${id}.title`),
        items: t(`technicalSkills.${id}.content`).split(',').map((s: string) => s.trim())
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('technicalSkills.title') }}</TextTitle>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <ItemCard v-for="group in skillGroups" :key="group.id" v-bind="group" />
            </div>
        </BaseCard>
    </section>
</template>
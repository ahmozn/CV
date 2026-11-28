<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import ItemCard from '../ui/ItemCard_ExamsResults.vue';
import TextTitle from '../ui/TextTitle.vue';
import { useI18n } from '../../composables/useI18n';
import tr from '../../locales/tr.json';

const { t } = useI18n();
const examKeys = Object.keys(tr.examsResults).filter(key => key !== 'title');

const examList = computed(() => {
    return examKeys.map(id => ({
        id,
        title: t(`examsResults.${id}.title`),
        year: t(`examsResults.${id}.year`),
        score: t(`examsResults.${id}.score`)
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('examsResults.title') }}</TextTitle>
            <div class="flex flex-col gap-4">
                <ItemCard v-for="exam in examList" :key="exam.id" v-bind="exam" />
            </div>
        </BaseCard>
    </section>
</template>
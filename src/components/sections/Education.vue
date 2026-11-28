<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import { useI18n } from '../../composables/useI18n';
import ItemCard from '../ui/ItemCard_Education.vue';
import TextTitle from '../ui/TextTitle.vue';
import tr from '../../locales/tr.json';

const { t } = useI18n();
const educationKeys = Object.keys(tr.education).filter(key => key !== 'title');

const educationList = computed(() => {
    return educationKeys.map(id => ({
        id,
        year: t(`education.${id}.year`),
        content: t(`education.${id}.content`),
        level: id
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('education.title') }}</TextTitle>
            <div class="flex flex-col gap-4">
                <ItemCard v-for="edu in educationList" :key="edu.id" v-bind="edu" />
            </div>
        </BaseCard>
    </section>
</template>
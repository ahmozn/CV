<script setup lang="ts">
import { computed } from 'vue';
import BaseCard from '../ui/BaseCard.vue';
import ItemCard from '../ui/ItemCard_ForeignLanguage.vue';
import TextTitle from '../ui/TextTitle.vue';
import { useI18n } from '../../composables/useI18n';
import tr from '../../locales/tr.json';

const { t } = useI18n();
const languageKeys = Object.keys(tr.foreignLanguage).filter(key => key !== 'title');

const languageUrls: Record<string, string> = {
    english: 'https://cert.efset.org/aBRex4'
};

const languages = computed(() => {
    return languageKeys.map(id => ({
        id,
        title: t(`foreignLanguage.${id}.title`),
        level: t(`foreignLanguage.${id}.level`),
        certificate: t(`foreignLanguage.${id}.certificate`),
        url: languageUrls[id] || ''
    }));
});
</script>

<template>
    <section>
        <BaseCard>
            <TextTitle>{{ t('foreignLanguage.title') }}</TextTitle>
            <div class="flex flex-col gap-4">
                <ItemCard v-for="lang in languages" :key="lang.id" v-bind="lang" />
            </div>
        </BaseCard>
    </section>
</template>
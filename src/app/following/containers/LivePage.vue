<script setup lang="ts">
import { useWindowFocus } from '@vueuse/core';
import { onMounted, watch } from 'vue';
import { TitleService } from '../../shared/services/title.service';
import Categories from '../components/Categories.vue';
import ContinueWatching from '../components/ContinueWatching.vue';
import FavouriteStreams from '../components/FavouriteStreams.vue';
import NonFavouriteStreams from '../components/NonFavouriteStreams.vue';
import ExploreCategory from '../components/ExploreCategory.vue';
import NoResults from '../components/NoResults.vue';
import { useFollowingStore } from '../stores/following.store';
import { NumberService } from '@/app/shared/services/number.service';
import Session from '@/app/shared/components/Session.vue';
import CardLiveFancySkeleton from '../components/CardLiveFancySkeleton.vue';
import CardLiveNormalSkeleton from '../components/CardLiveNormalSkeleton.vue';

TitleService.setTitle('Live');
const followingStore = useFollowingStore();
const focused = useWindowFocus();

onMounted(async () => {
    await followingStore.fetchAll();
});

watch(focused, async (isFocused) => {
    if (!isFocused) return;
    await followingStore.fetchAll();
});
</script>

<template>
    <Session>
        <template v-if="!followingStore.loading">
            <Categories />
            <FavouriteStreams />
            <NonFavouriteStreams />
            <NoResults />
            <ExploreCategory />

            <Section>
                <ZigZag></ZigZag>
            </Section>
            <!-- <ContinueWatching /> -->
        </template>

        <Section v-else>
            <div class="flex flex-col gap-20">
                <div class="flex gap-4 overflow-hidden">
                    <Skeleton v-for="n in 20" :key="n" class="h-[100px] shrink-0 aspect-120/160" />
                </div>

                <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-3">
                    <CardLiveFancySkeleton v-for="i in 3" />
                </div>

                <div
                    class="grid overflow-hidden max-lg:-mx-4 lg:-mx-2 lg:px-2 lg:gap-x-6 lg:gap-y-10 lg:grid-cols-3 l xl:grid-cols-4 2xl:grid-cols-5"
                >
                    <CardLiveNormalSkeleton v-for="i in 10" />
                </div>
            </div>
        </Section>
    </Session>
</template>

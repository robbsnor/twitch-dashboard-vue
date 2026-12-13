<script setup lang="ts">
import { NumberService } from '@/app/shared/services/number.service';
</script>

<template>
    <div>
        <div class="flex gap-4 items-center pb-4">
            <Skeleton class="rounded-full w-14 aspect-square h-auto" />
            <Skeleton :style="{ width: `${NumberService.generateRandomNumber(20, 40)}%` }" />
            <Skeleton class="w-8 ml-auto" />
        </div>

        <Skeleton :style="{ width: `${NumberService.generateRandomNumber(60, 100)}%` }" class="mb-4" />
        <Skeleton :style="{ width: `${NumberService.generateRandomNumber(40, 80)}%` }" class="mb-4" />

        <Skeleton class="h-auto aspect-video -mx-4 md:mx-0" />
    </div>
</template>

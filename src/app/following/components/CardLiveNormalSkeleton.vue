<script setup lang="ts">
import { NumberService } from '@/app/shared/services/number.service';
</script>

<template>
    <div class="flex flex-col gap-4">
        <Skeleton class="h-auto aspect-video" />

        <Skeleton :style="{ width: `${NumberService.generateRandomNumber(60, 100)}%` }" />

        <div class="flex gap-4 items-center">
            <Skeleton class="rounded-full w-12 aspect-square h-auto" />
            <Skeleton :style="{ width: `${NumberService.generateRandomNumber(20, 50)}%` }" />
        </div>
    </div>
</template>

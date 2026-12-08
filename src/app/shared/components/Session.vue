<script setup lang="ts">
import { useAuthStore } from '@/app/auth/stores/auth.store';

const authStore = useAuthStore();
</script>

<template>
    <template v-if="authStore.session?.user">
        <slot></slot>
    </template>
</template>

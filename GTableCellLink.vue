<script setup>
import { computed } from 'vue';

defineOptions({
    inheritAttrs: false
})

const props = defineProps({
    column: Object,
    row: Object,
});

const href = computed(() => {
    const { row, column } = props;
    return column.linkField.split('.').reduce((a, b) => a[b], row);
})

</script>

<template>
    <template v-if="href">
        <Link v-bind="$attrs" v-if="column.inertia" :href="href">
            {{ row[column.name] }}
        </Link>
        <a v-bind="$attrs" v-else :href="href">
            {{ row[column.name] }}
        </a>
    </template>
    <span v-bind="$attrs" v-else>{{ row[column.name] }}</span>
</template>
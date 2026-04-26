<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
    column: Object,
    row: Object,
});

const isTruthy = computed(() => {
    return props.row[props.column.name];
});

const isFalsy = computed(() => {
    return !props.row[props.column.name];
});

const showTruthyIcon = () => {
    return isTruthy.value && (!props.column.boolIcon || ['truthy', 'both'].includes(props.column.boolIcon));
};

const showFalsyIcon = () => {
    return isFalsy.value && (!props.column.boolIcon || ['falsy', 'both'].includes(props.column.boolIcon));
};

const trueIcon = computed(() => {
    return 'bi bi-' + props.column.trueIcon;
});

const falseIcon = computed(() => {
    return 'bi bi-' + props.column.falseIcon;
});

const iconStyle = computed(() => {
    const { column } = props;

    return {
        color: isTruthy.value ? column.trueColor : column.falseColor,
        fontSize: column.iconSize ?? '24px',
    };
});

const tooltip = computed(() => {
    const { column } = props;

    return isTruthy.value ? column.trueTooltip : column.falseTooltip;
});

</script>

<template>
    <span v-if="showTruthyIcon()" v-tooltip :aria-label="tooltip" :style="iconStyle">
        <i v-if="trueIcon" :class="trueIcon"></i>
    </span>
    <span v-if="showFalsyIcon()" v-tooltip :aria-label="tooltip" :style="iconStyle">
        <i v-if="falseIcon" :class="falseIcon"></i>
    </span>
</template>
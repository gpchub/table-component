<script setup>
import { computed } from 'vue';

import GTableBooleanIcon from './GTableBooleanIcon.vue';
import GTableCellLink from './GTableCellLink.vue';

const props = defineProps({
    column: Object,
    row: Object,
    highlightNegativeNumber: Boolean,
    type: {
        type: String,
        default: 'normal', // 'normal', 'checkbox', 'toggler', 'actions'
    },
});

const emit = defineEmits(['toggle-detail']);

const classes = computed(() => {
    const { type, column, row, highlightNegativeNumber } = props;

    let classes = '';

    if (type == 'toggler') {
        return classes;
    }

    if (type == 'actions') {
        classes += ' is-actions';
        return classes;
    }

    if (column.class) {
        classes += column.class;
    }

    if (column.sticky) {
        classes += ' sticky-col';
    }

    if (column.nowrap) {
        classes += ' whitespace-nowrap';
    }

    switch (column.align) {
        case 'left':
            classes += ' text-left';
            break;
        case 'center':
            classes += ' text-center';
            break;
        case 'right':
            classes += ' text-right';
            break;
        default:
            if (column.type == 'number') {
                classes += ' text-right';
            } else if (column.type == 'boolean') {
                classes += ' text-center';
            }
            break;
    }

    if (column.type == 'number' && highlightNegativeNumber && row[column.name] < 0) {
        classes += ' text-danger-500';
    }

    return classes;
});

const toggleDetail = (e) => {
    emit('toggle-detail', e);
}

const formatNumber = (value) => {
    const { column } = props;

    if (value === null || value === '' || value === 0) {
        return column.zeroAsDash ? '-' : value;
    }

    return numberHelper.formatNumber(value, column.decimalPlaces);
}

</script>

<template>
    <td v-if="type == 'normal'" :data-label="column.label" :class="classes" :style="{ width: column?.width }" :rowspan="column.rowspan" :colspan="column.colspan">
        <div v-if="column.display" v-html="column.display(row)"></div>
        <slot v-else>
            <template v-if="column.type == 'number'">
                {{ formatNumber(row[column.name]) }}
            </template>
            <span v-else-if="column.type == 'date'">
                {{ row[column.name] ? dateHelper.formatDate(row[column.name]) : '' }}
            </span>
            <span v-else-if="column.type == 'datetime'">
                {{ row[column.name] ? (column.seconds ? dateHelper.formatDateTimeLong(row[column.name]) : dateHelper.formatDateTime(row[column.name])) : '' }}
            </span>
            <span v-else-if="column.type == 'image'">
                <a v-if="column.hasLightbox"
                    :href="row[column.name]"
                    :data-title="row[column.captionField] ?? ''"
                    data-lightbox
                >
                    <img :src="row[column.name]" class="w-12 h-12 aspect-square rounded object-cover" />
                </a>
                <img v-else :src="row[column.name]" class="w-12 h-12 aspect-square rounded object-cover" />
            </span>
            <span v-else-if="column.type == 'color'">
                <span class="inline-block w-5 h-5 rounded" :style="{ backgroundColor: row[column.name] }"></span>
            </span>
            <GTableBooleanIcon v-else-if="column.type == 'boolean'" :column="column" :row="row" />
            <GTableCellLink v-else-if="column.type == 'link'" :column="column" :row="row" />
            <span v-else v-html="row[column.name] != null ? row[column.name] : ''"></span>
        </slot>
    </td>
    <td v-if="type == 'actions'" :class="classes">
        <slot></slot>
    </td>
    <td v-if="type == 'toggler'" :class="classes">
        <span class="cursor-pointer detail-toggle transition" @click="toggleDetail">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" class="transition text-green-700" fill="currentColor"><path d="M12 2C6.486 2 2 6.486 2 12s4.486 10 10 10 10-4.486 10-10S17.514 2 12 2zm0 18c-4.411 0-8-3.589-8-8s3.589-8 8-8 8 3.589 8 8-3.589 8-8 8z"></path><path d="M9.293 7.707 13.586 12l-4.293 4.293 1.414 1.414L16.414 12l-5.707-5.707z"></path></svg>

        </span>
    </td>
</template>
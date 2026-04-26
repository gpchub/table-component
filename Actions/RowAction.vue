<script setup>
import { computed, defineAsyncComponent } from 'vue';
import { router, Link } from '@inertiajs/vue3';
import has from '@/helpers/has';
const GTablePrint = defineAsyncComponent(() => import('@/Components/Table/Actions/GTablePrint.vue'));

defineOptions({
    inheritAttrs: false
})

const props = defineProps({
    row: Object,

    /** @type {import('vue').PropType<{
            as: string,
            actionName: string,
            actionMethod: string,
            linkField: string,
            icon: string,
            fontSize: string,
            title: string,
            iconOnly: boolean,
            requiresConfirmation: boolean,
            confirmTitleField: string,
            confirmMessage: string,
            confirmType: string,
            color: string,
            actionTitle: string,
            hideIfNoAction: boolean,
            openInNewTab: boolean,
            hasCustomHandler: boolean,
            permissionField: string
        }>}
     */
    options: {
        type: Object,
    }
});

const emit = defineEmits(['actionClick']);

const href = computed(() => {
    const { row, options: { linkField } } = props;

    if (!linkField) {
        return null;
    }

    return linkField.split('.').reduce((a, b) => a && a[b], row);
})

async function submit(evt) {
    let table = evt.target.closest('.table');
    const { row, options } = props;

    if (options.hasCustomHandler) {
        emit('actionClick', { row, action: options.actionName, event: evt });
        return;
    }

    let confirmOk = !options.requiresConfirmation;

    if (options.requiresConfirmation) {
        const dialog = new ConfirmDialog({
            questionTitle: options.actionTitle + ' ' + row[options.confirmTitleField],
            questionText: options.confirmMessage,
            type: options.confirmType,
        });

        confirmOk = await dialog.confirm();
    }

    if (confirmOk) {
        router.visit(href.value, {
            method: options.actionMethod,
            onStart: () => {
                table.classList.add('is-loading');
            },
            onFinish: () => {
                table.classList.remove('is-loading');
            },
        });
    }
}

const iconClass = computed(() => 'inline-block bi bi-' + props.options.icon);

const styles = computed(() => {
    const { options } = props;

    return {
        color: options.color ?? 'inherit',
        fontSize: options.fontSize ?? '20px',
    };
});

const tooltip = computed(() => {
    const { options } = props;

    return !options.iconOnly ? '' : options.title;
});

const show = computed(() => {
    const { options } = props;

    if (href.value || options.hasCustomHandler) {
        return true;
    }

    return !options.hideIfNoAction;
});

const hasPermission = computed(() => {
    const { row, options: { permissionField } } = props;

    if (!permissionField) {
        return true;
    }

    if (!has(row, permissionField)) {
        return true;
    }

    return permissionField.split('.').reduce((a, b) => a && a[b], row);
});

</script>

<template>
    <template v-if="show">
        <GTablePrint v-if="options.actionName === 'print'" :url="href" />
        <template v-else>
            <template v-if="hasPermission && (href || options.hasCustomHandler)">
                <component :is="options.openInNewTab ? 'a' : Link" v-if="options.as == 'link'"
                    class="whitespace-nowrap"
                    v-tooltip :aria-label="tooltip"
                    :href="href"
                    v-bind="$attrs"
                    :style="styles"
                    :target="options.openInNewTab ? '_blank' : null"
                >
                    <i :class="iconClass"></i> <span v-if="!options.iconOnly">{{ options.title }}</span>
                </component>
                <button class="whitespace-nowrap" v-else type="button" @click.prevent="submit" v-tooltip :aria-label="tooltip" v-bind="$attrs" :style="styles">
                    <i :class="iconClass"></i> <span v-if="!options.iconOnly">{{ options.title }}</span>
                </button>
            </template>
            <span v-else class="opacity-50 whitespace-nowrap" v-bind="$attrs" v-tooltip :aria-label="tooltip" :style="styles">
                <i :class="iconClass"></i> <span v-if="!options.iconOnly">{{ options.title }}</span>
            </span>
        </template>
    </template>
</template>
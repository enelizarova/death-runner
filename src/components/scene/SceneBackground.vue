<script setup lang="ts">
import { ref } from 'vue';

const props = withDefaults(defineProps<{ static?: boolean }>(), {
    static: false,
});

const townTrack = ref<HTMLElement | null>(null);
const treeTrack = ref<HTMLElement | null>(null);
const buildingTrack = ref<HTMLElement | null>(null);
const cloudTrack = ref<HTMLElement | null>(null);
const roadUpper = ref<HTMLElement | null>(null);
const grass = ref<HTMLElement | null>(null);
const assetUrl = (path: string) => `${import.meta.env.BASE_URL}assets/${path}`;
const buildingLayouts = [
    [1, 3, 2],
    [4, 5],
] as const;
const buildingFields = [...buildingLayouts, ...buildingLayouts];

defineExpose({ townTrack, treeTrack, buildingTrack, cloudTrack, roadUpper, grass });
</script>

<template>
    <div
        class="scene"
        :class="{ 'scene--static': props.static }"
        aria-hidden="true"
    >
        <div
            ref="cloudTrack"
            class="scene__cloud-track"
        >
            <div
                v-for="field in 2"
                :key="field"
                class="scene__cloud-field"
            >
                <img
                    class="scene__cloud scene__cloud--left"
                    :src="assetUrl('scene/cloud.svg')"
                    alt=""
                />
                <img
                    class="scene__cloud scene__cloud--center"
                    :src="assetUrl('scene/cloud.svg')"
                    alt=""
                />
                <img
                    class="scene__cloud scene__cloud--right"
                    :src="assetUrl('scene/cloud.svg')"
                    alt=""
                />
            </div>
        </div>
        <div
            ref="townTrack"
            class="scene__town-track"
        >
            <div
                v-for="field in 2"
                :key="field"
                class="scene__town-field"
            >
                <img
                    class="scene__town"
                    :src="assetUrl('scene/city-pattern.svg')"
                    alt=""
                />
            </div>
        </div>
        <div
            ref="treeTrack"
            class="scene__tree-track"
        >
            <div
                v-for="field in 2"
                :key="field"
                class="scene__tree-field"
            >
                <img
                    class="scene__tree scene__tree--right"
                    :src="assetUrl('scene/bush-pattern-2.svg')"
                    alt=""
                />
                <img
                    class="scene__tree scene__tree--left"
                    :src="assetUrl('scene/bush-pattern-1.svg')"
                    alt=""
                />
            </div>
        </div>
        <div
            ref="buildingTrack"
            class="scene__building-track"
        >
            <div
                v-for="(buildings, fieldIndex) in buildingFields"
                :key="fieldIndex"
                class="scene__building-field"
            >
                <img
                    v-for="building in buildings"
                    :key="building"
                    class="scene__building"
                    :class="`scene__building--${building}`"
                    :src="assetUrl(`scene/building-${building}.svg`)"
                    alt=""
                />
                <img
                    class="scene__building-shrub"
                    :class="`scene__building-shrub--${(fieldIndex % 2) + 1}`"
                    :src="assetUrl('scene/bush3.svg')"
                    alt=""
                />
            </div>
        </div>
        <div class="scene__bushes">
            <img
                class="scene__bush scene__bush--left"
                :src="assetUrl('scene/bush1.svg')"
                alt=""
            />
            <img
                class="scene__bush scene__bush--right"
                :src="assetUrl('scene/bush2.svg')"
                alt=""
            />
        </div>
        <div class="scene__road">
            <div
                ref="roadUpper"
                class="scene__road-upper"
            ></div>
            <div class="scene__road-lower"></div>
        </div>
        <div
            ref="grass"
            class="scene__grass"
        ></div>
    </div>
</template>

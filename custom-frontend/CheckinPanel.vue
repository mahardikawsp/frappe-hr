<template>
	<div class="flex flex-col bg-white rounded w-full py-6 px-4 border-none">
		<h2 class="text-lg font-bold text-gray-900">
			{{ __("Hey, {0} 👋", [employee?.data?.first_name]) }}
		</h2>

		<template v-if="settings.data?.allow_employee_checkin_from_mobile_app">
			<div class="font-medium text-sm text-gray-500 mt-1.5" v-if="lastLog">
				<span>{{ __("Last {0} was at {1}", [__(lastLogType), formatTimestamp(lastLog.time)]) }}</span>
				<span class="whitespace-pre"> &middot; </span>
				<router-link :to="{ name: 'EmployeeCheckinListView' }" v-slot="{ navigate }">
					<span @click="navigate" class="underline">View List</span>
				</router-link>
			</div>
			<Button
				class="mt-4 mb-1 drop-shadow-sm py-5 text-base"
				id="open-checkin-modal"
				@click="handleEmployeeCheckin"
			>
				<template #prefix>
					<FeatherIcon
						:name="nextAction.action === 'IN' ? 'arrow-right-circle' : 'arrow-left-circle'"
						class="w-4"
					/>
				</template>
				{{ nextAction.label }}
			</Button>
		</template>

		<div v-else class="font-medium text-sm text-gray-500 mt-1.5">
			{{ dayjs().format("ddd, D MMMM, YYYY") }}
		</div>
	</div>

	<ion-modal
		v-if="settings.data?.allow_employee_checkin_from_mobile_app"
		ref="modal"
		trigger="open-checkin-modal"
		:initial-breakpoint="1"
		:breakpoints="[0, 1]"
	>
        <div class="w-full rounded-lg border p-4 bg-gray-50">
        <div class="font-medium text-sm mb-3">
                📷 Ambil Selfie
        </div>

        <label
                class="flex items-center justify-center w-full h-32 border-2 border-dashed rounded-lg cursor-pointer bg-white hover:bg-gray-50"
        >
                <input
                type="file"
                accept="image/*"
                @change="handleSelfieUpload"
                class="hidden"
                />

                <div v-if="!selfiePreview" class="text-center">
                <div class="text-3xl mb-1">📸</div>
                <div class="text-sm text-gray-500">
                        Tap untuk mengambil foto
                </div>
                </div>

                <img
                v-if="selfiePreview"
                :src="selfiePreview"
                class="w-full h-full object-cover rounded-lg"
                />
        </label>

        <div
                v-if="selfiePreview"
                class="flex gap-2 mt-3"
        >
                <Button
                variant="solid"
                class="flex-1"
                @click="$refs.selfieInput?.click()"
                >
                Ganti Foto
                </Button>

                <Button
                variant="outline"
                class="flex-1"
                @click="removeSelfie"
                >
                Hapus
                </Button>
        </div>
        </div>
		<div class="h-120 w-full flex flex-col items-center justify-center gap-5 p-4 mb-5">
			<div class="flex flex-col gap-1.5 mt-2 items-center justify-center">
				<div class="font-bold text-xl">
					{{ dayjs(checkinTimestamp).format("hh:mm:ss a") }}
				</div>
				<div class="font-medium text-gray-500 text-sm">
					{{ dayjs().format("D MMM, YYYY") }}
				</div>
			</div>

			<template v-if="settings.data?.allow_geolocation_tracking">
				<span v-if="locationStatus" class="font-medium text-gray-500 text-sm">
					{{ locationStatus }}
				</span>

				<div class="rounded border-4 translate-z-0 block overflow-hidden w-full h-170">
					<iframe
						width="100%"
						height="170"
						frameborder="0"
						scrolling="no"
						marginheight="0"
						marginwidth="0"
						style="border: 0"
						:src="`https://maps.google.com/maps?q=${latitude},${longitude}&hl=en&z=15&amp;output=embed`"
					>
					</iframe>
				</div>
			</template>

			<Button :loading="checkins.insert.loading" variant="solid" class="w-full py-5 text-sm disabled:bg-gray-700" @click="submitLog(nextAction.action)">
				{{ __("Confirm {0}", [nextAction.label]) }}
			</Button>
		</div>
	</ion-modal>
</template>

<script setup>
import { createListResource, toast, FeatherIcon } from "frappe-ui"
import { computed, inject, ref, onMounted, onBeforeUnmount } from "vue"
import { IonModal, modalController } from "@ionic/vue"

import { formatTimestamp } from "@/utils/formatters"
import { settings } from "@/data/settings"

const DOCTYPE = "Employee Checkin"

const socket = inject("$socket")
const employee = inject("$employee")
const dayjs = inject("$dayjs")
const __ = inject("$translate")
const checkinTimestamp = ref(null)
const latitude = ref(0)
const longitude = ref(0)
const locationStatus = ref("")
const selfieFile = ref(null)
const selfiePreview = ref(null)
const selfieUrl = ref(null)
const removeSelfie = () => {
    selfieFile.value = null
    selfiePreview.value = null
    selfieUrl.value = null
}
const checkins = createListResource({
	doctype: DOCTYPE,
	fields: ["name", "employee", "employee_name", "log_type", "time", "device_id"],
	filters: {
		employee: employee.data.name,
	},
	orderBy: "time desc",
})
checkins.reload()

const lastLog = computed(() => {
	if (checkins.list.loading || !checkins.data) return {}
	return checkins.data[0]
})

const lastLogType = computed(() => {
	return lastLog?.value?.log_type === "IN" ? "check-in" : "check-out"
})

const nextAction = computed(() => {
	return lastLog?.value?.log_type === "IN"
		? { action: "OUT", label: __("Check Out") }
		: { action: "IN", label: __("Check In") }
})

const compressImage = (file, maxWidth = 800, quality = 0.7) => {
    return new Promise((resolve) => {
        const reader = new FileReader()

        reader.onload = (e) => {
            const img = new Image()

            img.onload = () => {
                const canvas = document.createElement("canvas")

                let width = img.width
                let height = img.height

                if (width > maxWidth) {
                    height = height * (maxWidth / width)
                    width = maxWidth
                }

                canvas.width = width
                canvas.height = height

                const ctx = canvas.getContext("2d")

                ctx.drawImage(img, 0, 0, width, height)

                canvas.toBlob(
                    (blob) => {
                        resolve(blob)
                    },
                    "image/jpeg",
                    quality
                )
            }

            img.src = e.target.result
        }

        reader.readAsDataURL(file)
    })
}

function handleLocationSuccess(position) {
	latitude.value = position.coords.latitude
	longitude.value = position.coords.longitude

	locationStatus.value = [
		__("Latitude: {0}°", [Number(latitude.value).toFixed(5)]),
		__("Longitude: {0}°", [Number(longitude.value).toFixed(5)]),
	].join(", ")
}

function handleLocationError(error) {
	locationStatus.value = "Unable to retrieve your location"
	if (error) locationStatus.value += `: ERROR(${error.code}): ${error.message}`
}

const fetchLocation = () => {
	if (!navigator.geolocation) {
		locationStatus.value = __("Geolocation is not supported by your current browser")
	} else {
		locationStatus.value = __("Locating...")
		navigator.geolocation.getCurrentPosition(handleLocationSuccess, handleLocationError)
	}
}

const handleEmployeeCheckin = () => {
	checkinTimestamp.value = dayjs().format("YYYY-MM-DD HH:mm:ss")

	if (settings.data?.allow_geolocation_tracking) {
		fetchLocation()
	}
}

const handleSelfieUploadOld = async (event) => {
    const file = event.target.files[0]

    if (!file) return

    selfieFile.value = file
    selfiePreview.value = URL.createObjectURL(file)

    const formData = new FormData()

    formData.append("file", file)
    formData.append("is_private", "1")

    try {
        const response = await fetch(
            "/api/method/upload_file",
            {
                method: "POST",
                body: formData,
                credentials: "include"
            }
        )

        const result = await response.json()

        selfieUrl.value = result.message.file_url
    } catch (err) {
        console.error(err)
        toast({
            title: "Error",
            text: "Upload selfie gagal"
        })
    }
}

const handleSelfieUpload = async (event) => {
    const file = event.target.files[0]

    if (!file) return
    if (file.size > 15 * 1024 * 1024) {
    toast({
        title: "Error",
        text: "Ukuran foto maksimal 15MB"
    })

    return
}

    const compressedBlob = await compressImage(
        file,
        800,
        0.7
    )

    const compressedFile = new File(
        [compressedBlob],
        file.name,
        {
            type: "image/jpeg"
        }
    )

    selfieFile.value = compressedFile

    selfiePreview.value =
        URL.createObjectURL(compressedFile)

    const formData = new FormData()

    formData.append(
        "file",
        compressedFile
    )

    formData.append(
        "is_private",
        0
    )

    try {
        const response = await fetch(
            "/api/method/upload_file",
            {
                method: "POST",
                body: formData,
                credentials: "include"
            }
        )

        const result = await response.json()

        selfieUrl.value =
            result.message.file_url

        console.log(
            "Uploaded:",
            selfieUrl.value
        )
    } catch (err) {
        console.error(err)
    }
}

const submitLog = (logType) => {
if (!selfieUrl.value) {
    toast({
        title: "Error",
        text: "Selfie wajib diambil terlebih dahulu"
    })
    return
}
	const actionLabel = logType === "IN" ? __("Check-in") : __("Check-out")

	checkins.insert.submit(
		{
			employee: employee.data.name,
			log_type: logType,
			time: checkinTimestamp.value,
			latitude: latitude.value,
			longitude: longitude.value,
                        custom_selfie: selfieUrl.value,
		},
		{
			onSuccess() {
                               selfieFile.value = null
                               selfiePreview.value = null
                               selfieUrl.value = null
				modalController.dismiss()
				toast({
					title: __("Success"),
					text: __("{0} successful!", [actionLabel]),
					icon: "check-circle",
					position: "bottom-center",
					iconClasses: "text-green-500",
				})
			},
			onError(error) {
				let messages = error.messages || []

				for (const message of messages) {
					toast({
						title: __("Error"),
						text: message || __("{0} failed!", [actionLabel]),
						icon: "alert-circle",
						position: "bottom-center",
						iconClasses: "text-red-500",
					})
				}
			},
		}
	)
}

onMounted(() => {
	socket.emit("doctype_subscribe", DOCTYPE)
	socket.on("list_update", (data) => {
		if (data.doctype == DOCTYPE) {
			checkins.reload()
		}
	})
})

onBeforeUnmount(() => {
	socket.emit("doctype_unsubscribe", DOCTYPE)
	socket.off("list_update")
})
</script>
<template>
  <div id="app">
    <div class="container">
      <h1>Vue Timeline CSV Analyzer</h1>

      <!-- CSV Upload Section -->
      <div class="card mb-4">
        <h2>CSV Datei hochladen</h2>
        <FileUpload
          mode="basic"
          name="csvFile"
          :multiple="false"
          accept=".csv"
          @select="handleFileSelect"
          :auto="true"
          chooseLabel="CSV Datei wählen"
          class="mb-3"
        />
        <small class="text-muted">
          Erwartete Spalten: ident, timestamp, position_latitude, position_longitude,
          ble_beacon_rssi, ble_receiver_ident
        </small>

        <!-- Processing Progress -->
        <div v-if="isProcessing" class="mt-3">
          <ProgressBar :value="processingProgress" :showValue="true" />
          <p class="text-center mt-2">{{ processingStatus }}</p>
        </div>

        <!-- Data Summary -->
        <div v-if="csvData.length > 0" class="mt-3">
          <Message severity="info" :closable="false">
            <strong>{{ csvData.length.toLocaleString() }}</strong> Records geladen,
            <strong>{{ identStats.length }}</strong> einzigartige Idents gefunden
          </Message>
        </div>
      </div>

      <!-- Time Range Filter -->
      <div class="card mb-4" v-if="identStats.length > 0">
        <h2>Zeitbereich Filter</h2>
        <div class="grid">
          <div class="col-12 md:col-6">
            <label for="startTime">Start Timestamp:</label>
            <Calendar
              id="startTime"
              v-model="startTimeFilter"
              showTime
              hourFormat="24"
              dateFormat="yy-mm-dd"
              :min-date="minAvailableDate"
              :max-date="maxAvailableDate"
              @date-select="applyTimeFilter"
              placeholder="Frühestes verfügbares Datum"
            />
          </div>
          <div class="col-12 md:col-6">
            <label for="endTime">End Timestamp:</label>
            <Calendar
              id="endTime"
              v-model="endTimeFilter"
              showTime
              hourFormat="24"
              dateFormat="yy-mm-dd"
              :min-date="minAvailableDate"
              :max-date="maxAvailableDate"
              @date-select="applyTimeFilter"
              placeholder="Spätestes verfügbares Datum"
            />
          </div>
        </div>
        <div class="mt-3">
          <Button
            icon="pi pi-times"
            label="Filter zurücksetzen"
            @click="resetTimeFilter"
            severity="secondary"
            outlined
          />
          <span class="ml-3 time-filter-status" v-if="timeFilterActive">
            <i class="pi pi-info-circle"></i>
            Zeitfilter aktiv: {{ filteredRecordsCount.toLocaleString() }} von
            {{ csvData.length.toLocaleString() }} Records
          </span>
        </div>
      </div>

      <!-- Performance Settings -->
      <div class="card mb-4" v-if="identStats.length > 0">
        <h2>Performance Einstellungen</h2>
        <div class="grid">
          <div class="col-12 md:col-4">
            <label for="maxPoints">Max. Punkte pro Ident:</label>
            <InputNumber
              id="maxPoints"
              v-model="maxPointsPerIdent"
              :min="10"
              :max="10000"
              :step="10"
              @input="updateMap"
            />
          </div>
          <div class="col-12 md:col-4">
            <label for="sampling">Sampling-Intervall (Sekunden):</label>
            <InputNumber
              id="sampling"
              v-model="samplingInterval"
              :min="1"
              :max="3600"
              :step="1"
              @input="updateMap"
            />
          </div>
          <div class="col-12 md:col-4">
            <label for="maxIdents">Max. Idents auf Karte:</label>
            <InputNumber
              id="maxIdents"
              v-model="maxIdentsOnMap"
              :min="1"
              :max="50"
              :step="1"
              @input="limitSelectedIdents"
            />
          </div>
        </div>
      </div>

      <!-- Idents Table Section -->
      <div class="card mb-4" v-if="identStats.length > 0">
        <h2>Ident Statistiken</h2>
        <DataTable
          v-model:selection="selectedIdents"
          :value="identStats"
          selectionMode="multiple"
          :metaKeySelection="false"
          dataKey="ident"
          tableStyle="min-width: 50rem"
          :paginator="true"
          :rows="20"
          :rowsPerPageOptions="[20, 50, 100]"
          paginatorTemplate="FirstPageLink PrevPageLink PageLinks NextPageLink LastPageLink CurrentPageReport RowsPerPageDropdown"
          currentPageReportTemplate="Zeige {first} bis {last} von {totalRecords} Idents"
          sortField="recordCount"
          :sortOrder="-1"
        >
          <Column selectionMode="multiple" headerStyle="width: 3rem"></Column>
          <Column field="ident" header="Ident" sortable></Column>
          <Column field="recordCount" header="Anzahl Records" sortable>
            <template #body="slotProps">
              {{ slotProps.data.recordCount.toLocaleString() }}
            </template>
          </Column>
          <Column field="earliestTimestamp" header="Frühester Timestamp" sortable></Column>
          <Column field="latestTimestamp" header="Spätester Timestamp" sortable></Column>
          <Column field="maxDistance" header="Größter Abstand (km)" sortable>
            <template #body="slotProps">
              {{ slotProps.data.maxDistance.toFixed(2) }}
            </template>
          </Column>
          <Column field="duration" header="Dauer (Stunden)" sortable>
            <template #body="slotProps">
              {{ slotProps.data.duration.toFixed(2) }}
            </template>
          </Column>
          <Column field="receiverIdents" header="Receiver Idents" sortable>
            <template #body="slotProps">
              <div v-if="slotProps.data.receiverIdents.length <= 3">
                <Tag
                  v-for="receiver in slotProps.data.receiverIdents"
                  :key="receiver"
                  :value="receiver"
                  class="mr-1"
                />
              </div>
              <div v-else>
                <Tag
                  v-for="receiver in slotProps.data.receiverIdents.slice(0, 2)"
                  :key="receiver"
                  :value="receiver"
                  class="mr-1"
                />
                <Tag
                  :value="`+${slotProps.data.receiverIdents.length - 2} weitere`"
                  severity="info"
                />
              </div>
            </template>
          </Column>
          <Column field="rssiMax" header="RSSI Max" sortable>
            <template #body="slotProps"> {{ slotProps.data.rssiMax.toFixed(1) }} dBm </template>
          </Column>
          <Column field="rssiMin" header="RSSI Min" sortable>
            <template #body="slotProps"> {{ slotProps.data.rssiMin.toFixed(1) }} dBm </template>
          </Column>
          <Column field="rssiAvg" header="RSSI Ø" sortable>
            <template #body="slotProps"> {{ slotProps.data.rssiAvg.toFixed(1) }} dBm </template>
          </Column>
        </DataTable>
      </div>

      <!-- Map Section -->
      <div class="card" v-if="selectedIdents.length > 0">
        <h2>Karte - Ausgewählte Idents</h2>
        <div class="map-controls mb-3">
          <Button
            icon="pi pi-refresh"
            label="Karte neu laden"
            @click="forceReloadMap"
            :loading="isMapUpdating"
          />
          <span class="ml-3"> {{ visiblePoints.toLocaleString() }} Punkte auf der Karte </span>
        </div>
        <div id="map" style="height: 500px; width: 100%"></div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, nextTick, computed } from 'vue'
import FileUpload from 'primevue/fileupload'
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'
import ProgressBar from 'primevue/progressbar'
import Message from 'primevue/message'
import Button from 'primevue/button'
import InputNumber from 'primevue/inputnumber'
import Calendar from 'primevue/calendar'
import Tag from 'primevue/tag'
import type { FileUploadSelectEvent } from 'primevue/fileupload'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

// Types
interface CSVRecord {
  ident: string
  timestamp: string
  position_latitude: number
  position_longitude: number
  ble_beacon_rssi: number
  ble_receiver_ident: string
}

interface IdentStat {
  ident: string
  recordCount: number
  earliestTimestamp: string
  latestTimestamp: string
  maxDistance: number
  duration: number
  receiverIdents: string[]
  rssiMax: number
  rssiMin: number
  rssiAvg: number
}

// Reactive data
const csvData = ref<CSVRecord[]>([])
const identStats = ref<IdentStat[]>([])
const selectedIdents = ref<IdentStat[]>([])
const isProcessing = ref(false)
const processingProgress = ref(0)
const processingStatus = ref('')
const isMapUpdating = ref(false)
const visiblePoints = ref(0)

// Time filter variables
const startTimeFilter = ref<Date | null>(null)
const endTimeFilter = ref<Date | null>(null)
const minAvailableDate = ref<Date | undefined>(undefined)
const maxAvailableDate = ref<Date | undefined>(undefined)

// Performance settings
const maxPointsPerIdent = ref(1000)
const samplingInterval = ref(30) // seconds
const maxIdentsOnMap = ref(10)

let map: L.Map | null = null
const markers: L.LayerGroup = L.layerGroup()
const polylines: L.LayerGroup = L.layerGroup()

// Computed properties
const timeFilterActive = computed(() => {
  return startTimeFilter.value !== null || endTimeFilter.value !== null
})

const filteredRecordsCount = computed(() => {
  return filteredData.value.length
})

// Computed property for filtered data
const filteredData = computed(() => {
  if (!timeFilterActive.value) return csvData.value

  return csvData.value.filter((record) => {
    const recordTime = new Date(record.timestamp)
    const startTime = startTimeFilter.value
    const endTime = endTimeFilter.value

    if (startTime && recordTime < startTime) return false
    if (endTime && recordTime > endTime) return false

    return true
  })
})

// Watch for changes in filtered data and recalculate statistics
watch(
  filteredData,
  async (newData) => {
    if (newData.length > 0) {
      console.log('Recalculating statistics for filtered data:', newData.length, 'records')
      try {
        const stats = await calculateIdentStats(newData)
        identStats.value = stats
      } catch (error) {
        console.error('Error recalculating statistics:', error)
      }
    }
  },
  { deep: true },
)

// Get filtered data based on time range
const getFilteredData = (): CSVRecord[] => {
  return filteredData.value
}

// Robust CSV line parser that handles quotes and commas within fields
const parseCSVLine = (line: string): string[] => {
  const result: string[] = []
  let current = ''
  let inQuotes = false

  for (let i = 0; i < line.length; i++) {
    const char = line[i]

    if (char === '"') {
      if (inQuotes && line[i + 1] === '"') {
        // Escaped quote
        current += '"'
        i++ // Skip next quote
      } else {
        // Toggle quote state
        inQuotes = !inQuotes
      }
    } else if (char === ',' && !inQuotes) {
      // Field delimiter
      result.push(current.trim())
      current = ''
    } else {
      current += char
    }
  }

  // Add the last field
  result.push(current.trim())
  return result
}

// Web Worker for CSV parsing (fallback to main thread)
const parseCSVAsync = async (csvText: string): Promise<CSVRecord[]> => {
  return new Promise((resolve, reject) => {
    const lines = csvText.trim().split('\n')
    if (lines.length < 2) {
      reject(new Error('CSV-Datei muss mindestens eine Header-Zeile und eine Datenzeile enthalten'))
      return
    }

    const headers = parseCSVLine(lines[0])
    const records: CSVRecord[] = []

    console.log('Headers found:', headers)

    // Validate expected headers (case-insensitive and flexible)
    const expectedHeaders = [
      'ident',
      'timestamp',
      'position_latitude',
      'position_longitude',
      'ble_beacon_rssi',
      'ble_receiver_ident',
    ]
    const headerLower = headers.map((h) => h.toLowerCase())
    const missingHeaders = expectedHeaders.filter(
      (expected) =>
        !headerLower.some((header) => header.includes(expected.toLowerCase().replace('_', ''))),
    )

    if (missingHeaders.length > 0) {
      console.warn(`Einige erwartete Spalten wurden nicht gefunden: ${missingHeaders.join(', ')}`)
      console.log('Verfügbare Spalten:', headers)
      // Don't reject, try to continue with available columns
    }

    // Get column indices (flexible matching)
    const findColumnIndex = (searchTerms: string[]): number => {
      for (const term of searchTerms) {
        const index = headerLower.findIndex((h) => h.includes(term.toLowerCase()))
        if (index !== -1) return index
      }
      return -1
    }

    const columnIndices = {
      ident: findColumnIndex(['ident', 'id']),
      timestamp: findColumnIndex(['timestamp', 'time', 'datetime']),
      position_latitude: findColumnIndex(['latitude', 'lat', 'position_latitude']),
      position_longitude: findColumnIndex(['longitude', 'lon', 'lng', 'position_longitude']),
      ble_beacon_rssi: findColumnIndex(['rssi', 'signal', 'ble_beacon_rssi']),
      ble_receiver_ident: findColumnIndex(['receiver', 'ble_receiver_ident', 'beacon']),
    }

    console.log('Column indices:', columnIndices)

    const batchSize = 10000
    let currentIndex = 1

    const processBatch = () => {
      const endIndex = Math.min(currentIndex + batchSize, lines.length)

      for (let i = currentIndex; i < endIndex; i++) {
        const line = lines[i].trim()
        if (line === '') continue // Skip empty lines

        const values = parseCSVLine(line)
        if (values.length >= headers.length) {
          // Get values by column index (with fallbacks)
          const ident = columnIndices.ident >= 0 ? values[columnIndices.ident] : ''
          const timestamp = columnIndices.timestamp >= 0 ? values[columnIndices.timestamp] : ''
          const lat =
            columnIndices.position_latitude >= 0
              ? parseFloat(values[columnIndices.position_latitude])
              : NaN
          const lon =
            columnIndices.position_longitude >= 0
              ? parseFloat(values[columnIndices.position_longitude])
              : NaN
          const rssi =
            columnIndices.ble_beacon_rssi >= 0
              ? parseFloat(values[columnIndices.ble_beacon_rssi])
              : NaN
          const receiverIdent =
            columnIndices.ble_receiver_ident >= 0 ? values[columnIndices.ble_receiver_ident] : ''

          // More lenient validation
          if (
            ident &&
            ident !== 'ident' &&
            ident !== '' &&
            timestamp &&
            timestamp !== 'timestamp' &&
            timestamp !== '' &&
            !isNaN(lat) &&
            !isNaN(lon)
          ) {
            // Removed RSSI requirement for more flexibility
            const record: CSVRecord = {
              ident: ident,
              timestamp: timestamp,
              position_latitude: lat,
              position_longitude: lon,
              ble_beacon_rssi: isNaN(rssi) ? 0 : rssi, // Default to 0 if missing
              ble_receiver_ident: receiverIdent || '',
            }
            records.push(record)
          } else {
            // Debug: Log invalid records for the first few
            if (records.length < 10) {
              console.warn('Invalid record at line', i + 1, ':', {
                ident,
                timestamp,
                lat,
                lon,
                rssi,
                isIdentValid: ident && ident !== 'ident' && ident !== '',
                isTimestampValid: timestamp && timestamp !== 'timestamp' && timestamp !== '',
                isLatValid: !isNaN(lat),
                isLonValid: !isNaN(lon),
                rawValues: values,
                columnIndices,
              })
            }
          }
        }
      }

      currentIndex = endIndex
      const totalDataLines = lines.length - 1 // Exclude header
      const processedDataLines = currentIndex - 1 // Exclude header
      processingProgress.value = Math.round((processedDataLines / totalDataLines) * 100)
      processingStatus.value = `${processedDataLines.toLocaleString()} von ${totalDataLines.toLocaleString()} Datenzeilen verarbeitet`

      if (currentIndex < lines.length) {
        setTimeout(processBatch, 10) // Non-blocking
      } else {
        // Final debug information
        console.log('CSV Parsing completed:', {
          totalLines: lines.length,
          dataLines: lines.length - 1,
          validRecords: records.length,
          sampleHeaders: headers,
          sampleFirstDataLine: lines.length > 1 ? lines[1] : 'No data',
          firstFewIdents: records.slice(0, 10).map((r) => r.ident),
        })
        resolve(records)
      }
    }

    processBatch()
  })
}

// Optimized distance calculation
const calculateDistance = (lat1: number, lon1: number, lat2: number, lon2: number): number => {
  const R = 6371
  const dLat = ((lat2 - lat1) * Math.PI) / 180
  const dLon = ((lon2 - lon1) * Math.PI) / 180
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos((lat1 * Math.PI) / 180) *
      Math.cos((lat2 * Math.PI) / 180) *
      Math.sin(dLon / 2) *
      Math.sin(dLon / 2)
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
  return R * c
}

// Optimized statistics calculation
const calculateIdentStats = async (data: CSVRecord[]): Promise<IdentStat[]> => {
  return new Promise((resolve, reject) => {
    try {
      console.log('calculateIdentStats called with', data.length, 'records')

      if (data.length === 0) {
        console.warn('No data provided to calculateIdentStats')
        resolve([])
        return
      }

      const identGroups = new Map<string, CSVRecord[]>()

      // Group by ident
      data.forEach((record) => {
        if (!identGroups.has(record.ident)) {
          identGroups.set(record.ident, [])
        }
        identGroups.get(record.ident)!.push(record)
      })

      console.log('Grouped into', identGroups.size, 'unique idents')

      const stats: IdentStat[] = []
      const identArray = Array.from(identGroups.keys())
      let processedIdents = 0

      const processIdent = (ident: string) => {
        try {
          const records = identGroups.get(ident)!
          records.sort((a, b) => new Date(a.timestamp).getTime() - new Date(b.timestamp).getTime())

          // Optimized max distance calculation - sample points if too many
          let maxDistance = 0
          const sampleSize = Math.min(records.length, 100) // Limit for performance
          const step = Math.max(1, Math.floor(records.length / sampleSize))

          for (let i = 0; i < records.length; i += step) {
            for (let j = i + step; j < records.length; j += step) {
              const distance = calculateDistance(
                records[i].position_latitude,
                records[i].position_longitude,
                records[j].position_latitude,
                records[j].position_longitude,
              )
              maxDistance = Math.max(maxDistance, distance)
            }
          }

          // Calculate duration with error handling
          let duration = 0
          try {
            const startTime = new Date(records[0].timestamp).getTime()
            const endTime = new Date(records[records.length - 1].timestamp).getTime()
            duration = (endTime - startTime) / (1000 * 60 * 60) // hours

            if (isNaN(duration)) {
              duration = 0
            }
          } catch (timeError) {
            console.warn('Error calculating duration for ident', ident, ':', timeError)
            duration = 0
          }

          // Calculate RSSI statistics
          const rssiValues = records
            .map((record) => record.ble_beacon_rssi)
            .filter((rssi) => !isNaN(rssi) && rssi !== 0)

          let rssiMax = 0
          let rssiMin = 0
          let rssiAvg = 0

          if (rssiValues.length > 0) {
            rssiMax = Math.max(...rssiValues)
            rssiMin = Math.min(...rssiValues)
            rssiAvg = rssiValues.reduce((sum, val) => sum + val, 0) / rssiValues.length
          }

          // Collect unique receiver idents
          const receiverIdents = [
            ...new Set(records.map((record) => record.ble_receiver_ident).filter(Boolean)),
          ]

          stats.push({
            ident,
            recordCount: records.length,
            earliestTimestamp: records[0].timestamp,
            latestTimestamp: records[records.length - 1].timestamp,
            maxDistance,
            duration,
            receiverIdents,
            rssiMax,
            rssiMin,
            rssiAvg,
          })

          processedIdents++
          processingProgress.value = Math.round((processedIdents / identArray.length) * 100)
          processingStatus.value = `${processedIdents} von ${identArray.length} Idents verarbeitet`
        } catch (identError) {
          console.error('Error processing ident', ident, ':', identError)
          processedIdents++
        }
      }

      // Process idents in batches
      let currentIdentIndex = 0
      const processBatch = () => {
        try {
          const endIndex = Math.min(currentIdentIndex + 10, identArray.length)

          for (let i = currentIdentIndex; i < endIndex; i++) {
            processIdent(identArray[i])
          }

          currentIdentIndex = endIndex

          if (currentIdentIndex < identArray.length) {
            setTimeout(processBatch, 10)
          } else {
            console.log('Statistics calculation completed:', stats.length, 'idents processed')
            resolve(stats.sort((a, b) => b.recordCount - a.recordCount))
          }
        } catch (batchError) {
          console.error('Error in processBatch:', batchError)
          reject(batchError)
        }
      }

      processBatch()
    } catch (error) {
      console.error('Error in calculateIdentStats:', error)
      reject(error)
    }
  })
}

// Sample data points for performance
const sampleDataPoints = (records: CSVRecord[]): CSVRecord[] => {
  if (records.length <= maxPointsPerIdent.value) {
    return records
  }

  // Time-based sampling
  const timeSpan =
    new Date(records[records.length - 1].timestamp).getTime() -
    new Date(records[0].timestamp).getTime()
  const intervalMs = samplingInterval.value * 1000

  if (timeSpan / intervalMs > maxPointsPerIdent.value) {
    // Use time-based sampling
    const sampledRecords: CSVRecord[] = []
    let lastTime = 0

    records.forEach((record) => {
      const recordTime = new Date(record.timestamp).getTime()
      if (recordTime - lastTime >= intervalMs) {
        sampledRecords.push(record)
        lastTime = recordTime
      }
    })

    return sampledRecords
  } else {
    // Use step-based sampling
    const step = Math.ceil(records.length / maxPointsPerIdent.value)
    return records.filter((_, index) => index % step === 0)
  }
}

// Handle file selection
const handleFileSelect = async (event: FileUploadSelectEvent) => {
  const file = event.files[0]
  if (file) {
    isProcessing.value = true
    processingProgress.value = 0
    processingStatus.value = 'Datei wird gelesen...'

    try {
      const reader = new FileReader()
      reader.onload = async (e) => {
        try {
          const csvText = e.target?.result as string
          processingStatus.value = 'CSV wird analysiert...'

          console.log('Starting CSV parsing...')
          csvData.value = await parseCSVAsync(csvText)
          console.log('CSV parsing completed, records found:', csvData.value.length)

          // Set time range bounds
          processingStatus.value = 'Zeitbereich wird ermittelt...'
          updateTimeRangeBounds()

          processingStatus.value = 'Statistiken werden berechnet...'
          console.log('Starting statistics calculation...')
          identStats.value = await calculateIdentStats(csvData.value)
          console.log('Statistics calculation completed, idents found:', identStats.value.length)

          // Debug output
          console.log('CSV verarbeitet:', {
            totalRecords: csvData.value.length,
            uniqueIdents: new Set(csvData.value.map((r) => r.ident)).size,
            sampleRecords: csvData.value.slice(0, 5),
            identCounts: csvData.value.reduce(
              (acc, record) => {
                acc[record.ident] = (acc[record.ident] || 0) + 1
                return acc
              },
              {} as Record<string, number>,
            ),
          })

          isProcessing.value = false
          processingStatus.value = 'Fertig!'
        } catch (parseError) {
          console.error('CSV-Parsing-Fehler:', parseError)
          console.error(
            'Error stack:',
            parseError instanceof Error ? parseError.stack : 'No stack trace',
          )
          isProcessing.value = false
          processingStatus.value = `Fehler: ${parseError instanceof Error ? parseError.message : 'Unbekannter Fehler beim Parsen der CSV'}`
        }
      }
      reader.readAsText(file)
    } catch (error) {
      console.error('Fehler beim Verarbeiten der Datei:', error)
      isProcessing.value = false
      processingStatus.value = 'Fehler beim Verarbeiten der Datei'
    }
  }
}

// Update time range bounds based on data
const updateTimeRangeBounds = () => {
  if (csvData.value.length === 0) return

  try {
    const timestamps = csvData.value.map((record) => {
      const date = new Date(record.timestamp)
      if (isNaN(date.getTime())) {
        console.warn('Invalid timestamp:', record.timestamp)
        return new Date() // Fallback to current date
      }
      return date
    })

    const validTimestamps = timestamps.filter((d) => !isNaN(d.getTime()))
    if (validTimestamps.length > 0) {
      minAvailableDate.value = new Date(Math.min(...validTimestamps.map((d) => d.getTime())))
      maxAvailableDate.value = new Date(Math.max(...validTimestamps.map((d) => d.getTime())))

      console.log('Time range bounds set:', {
        min: minAvailableDate.value,
        max: maxAvailableDate.value,
        validTimestamps: validTimestamps.length,
        totalRecords: csvData.value.length,
      })
    }
  } catch (error) {
    console.error('Error setting time range bounds:', error)
  }
}

// Apply time filter
const applyTimeFilter = () => {
  console.log('Applying time filter:', {
    start: startTimeFilter.value,
    end: endTimeFilter.value,
    totalRecords: csvData.value.length,
  })

  // The filtered data will be automatically recalculated via filteredData computed property
  // Just update the map if there are selected idents
  if (selectedIdents.value.length > 0) {
    updateMap()
  }
}

// Reset time filter
const resetTimeFilter = () => {
  console.log('Resetting time filter')
  startTimeFilter.value = null
  endTimeFilter.value = null

  // The filtered data will be automatically recalculated via filteredData computed property
  // Just update the map if there are selected idents
  if (selectedIdents.value.length > 0) {
    updateMap()
  }
}

// Limit selected idents for performance
const limitSelectedIdents = () => {
  if (selectedIdents.value.length > maxIdentsOnMap.value) {
    selectedIdents.value = selectedIdents.value.slice(0, maxIdentsOnMap.value)
  }
}

// Force reload map (for button)
const forceReloadMap = async () => {
  console.log('Force reloading map...')
  isMapUpdating.value = true

  try {
    // Wait a bit to show loading state
    await new Promise((resolve) => setTimeout(resolve, 100))

    // Reinitialize map completely
    initMap()

    // Wait for map to be ready
    await nextTick()

    // Update map content
    await updateMap()

    console.log('Map force reload completed')
  } catch (error) {
    console.error('Error force reloading map:', error)
  } finally {
    isMapUpdating.value = false
  }
}

// Initialize map
const initMap = () => {
  try {
    // Check if map container exists
    const mapContainer = document.getElementById('map')
    if (!mapContainer) {
      console.error('Map container not found')
      return
    }

    // Destroy existing map if it exists
    if (map) {
      map.remove()
      map = null
    }

    // Create new map
    map = L.map('map').setView([51.505, -0.09], 13)

    // Add tile layer
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors',
    }).addTo(map)

    // Initialize layer groups
    markers.clearLayers()
    polylines.clearLayers()

    // Add layer groups to map
    markers.addTo(map)
    polylines.addTo(map)

    console.log('Map initialized successfully')
  } catch (error) {
    console.error('Error initializing map:', error)
  }
}

// Optimized map update
const updateMap = async () => {
  // Initialize map if it doesn't exist
  if (!map) {
    initMap()
  }

  if (!map) {
    console.error('Map could not be initialized')
    return
  }

  isMapUpdating.value = true

  try {
    // Clear existing layers
    markers.clearLayers()
    polylines.clearLayers()
    visiblePoints.value = 0

    const colors = ['#3b82f6', '#ef4444', '#10b981', '#f59e0b', '#8b5cf6', '#f97316']
    const filteredData = getFilteredData()

    // Wait for DOM updates
    await nextTick()

    // Check if we have selected idents
    if (selectedIdents.value.length === 0) {
      console.log('No idents selected for map display')
      isMapUpdating.value = false
      return
    }

    console.log('Updating map with', selectedIdents.value.length, 'selected idents')

    // Process idents in batches for better performance
    for (let i = 0; i < selectedIdents.value.length; i++) {
      const stat = selectedIdents.value[i]
      const color = colors[i % colors.length]

      let identRecords = filteredData
        .filter((record) => record.ident === stat.ident)
        .sort((a, b) => new Date(a.timestamp).getTime() - new Date(b.timestamp).getTime())

      if (identRecords.length === 0) {
        console.warn(`No records found for ident: ${stat.ident}`)
        continue
      }

      // Sample data points for performance
      identRecords = sampleDataPoints(identRecords)
      visiblePoints.value += identRecords.length

      const latlngs: L.LatLng[] = []

      identRecords.forEach((record, recordIndex) => {
        const latlng = L.latLng(record.position_latitude, record.position_longitude)
        latlngs.push(latlng)

        // Add marker
        const marker = L.circleMarker(latlng, {
          color: color,
          fillColor: color,
          fillOpacity: 0.7,
          radius: 4,
        })

        // Enhanced popup with more information
        marker.bindPopup(`
          <div style="min-width: 200px;">
            <b>Ident:</b> ${record.ident}<br>
            <b>Timestamp:</b> ${record.timestamp}<br>
            <b>Position:</b> ${record.position_latitude.toFixed(6)}, ${record.position_longitude.toFixed(6)}<br>
            <b>Sequence:</b> ${recordIndex + 1}/${identRecords.length}<br>
            ${record.ble_beacon_rssi !== 0 ? `<b>RSSI:</b> ${record.ble_beacon_rssi.toFixed(1)} dBm<br>` : ''}
            ${record.ble_receiver_ident ? `<b>Receiver:</b> ${record.ble_receiver_ident}<br>` : ''}
          </div>
        `)

        markers.addLayer(marker)
      })

      // Add polyline connecting points
      if (latlngs.length > 1) {
        const polyline = L.polyline(latlngs, {
          color: color,
          weight: 2,
          opacity: 0.8,
        })
        polylines.addLayer(polyline)
      }
    }

    // Fit map to show all markers only if we have markers
    const allMarkers = markers.getLayers()
    if (allMarkers.length > 0) {
      const group = L.featureGroup(allMarkers as L.Layer[])
      try {
        map.fitBounds(group.getBounds().pad(0.1))
      } catch (boundsError) {
        console.warn('Could not fit bounds, using default view', boundsError)
        map.setView([51.505, -0.09], 13)
      }
    } else {
      console.warn('No markers to display on map')
    }

    console.log('Map updated successfully with', visiblePoints.value, 'visible points')
  } catch (error) {
    console.error('Error updating map:', error)
  } finally {
    isMapUpdating.value = false
  }
}

// Watch for selected idents changes
watch(
  selectedIdents,
  async (newSelection, oldSelection) => {
    console.log('Selected idents changed:', {
      newCount: newSelection.length,
      oldCount: oldSelection?.length || 0,
      idents: newSelection.map((s) => s.ident),
    })

    if (newSelection.length > 0) {
      await nextTick()

      // Check if map container exists in DOM
      const mapContainer = document.getElementById('map')
      if (!mapContainer) {
        console.warn('Map container not found in DOM, waiting...')
        // Wait a bit more for DOM to be ready
        await new Promise((resolve) => setTimeout(resolve, 100))
      }

      if (!map) {
        console.log('Initializing map for first time...')
        initMap()
      }

      await updateMap()
    } else {
      console.log('No idents selected, clearing map')
      if (map) {
        markers.clearLayers()
        polylines.clearLayers()
        visiblePoints.value = 0
      }
    }
  },
  { deep: true },
)

onMounted(() => {
  // Fix for leaflet icons
  delete (L.Icon.Default.prototype as any)._getIconUrl
  L.Icon.Default.mergeOptions({
    iconRetinaUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon-2x.png',
    iconUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-icon.png',
    shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png',
  })
})
</script>

<style>
/* Calendar */
:deep(.p-calendar) {
  width: 100%;
}

:deep(.p-calendar .p-inputtext) {
  width: 100%;
}

/* Info message styling */
.pi-info-circle {
  color: #3b82f6;
  margin-right: 0.5rem;
}

/* Time filter status */
.time-filter-status {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #6b7280;
  font-size: 0.875rem;
}
</style>

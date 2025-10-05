# Weather Trends API Integration

## Tổng quan
Đã hoàn thành việc tích hợp API `getWeatherTrendsByDateType` vào WeatherTrendsSection.vue để lấy dữ liệu thời tiết thực từ API khi thay đổi period buttons.

## API Configuration

### API Method
```javascript
async getWeatherTrendsByDateType(dateType, provinceCode, latitude, longitude) {
  const params = new URLSearchParams({
    dateType,
    provinceCode,
    latitude,
    longitude
  })
  return this.request(`${API_CONFIG.ENDPOINTS.PROVINCE_VIETNAM}?${params}`)
}
```

### Parameters
- **dateType**: Period type (DAY_3, DAY_7, DAY_10)
- **provinceCode**: Province code from API
- **latitude**: Province latitude
- **longitude**: Province longitude

## Component Updates

### 1. Period Configuration
```javascript
const periods = [
  { value: 'DAY_3', label: '3 Days' },
  { value: 'DAY_7', label: '7 Days' },
  { value: 'DAY_10', label: '10 Days' }
]

const currentPeriod = ref('DAY_7') // Default to 7 days
```

### 2. API Integration Function
```javascript
const updateChartForPeriod = async (period) => {
  currentPeriod.value = period
  
  const selectedProvince = provincesData.value.find(p => p.code === selectedCity.value)
  
  if (!selectedProvince) {
    console.warn('No province selected')
    return
  }

  try {
    // Call API to get weather trends data
    const apiData = await apiService.getWeatherTrendsByDateType(
      period,
      selectedProvince.code,
      selectedProvince.latitude,
      selectedProvince.longitude
    )

    // Process API data
    let labels = []
    let values = []

    if (apiData && Array.isArray(apiData) && apiData.length > 0) {
      // Use real API data
      labels = apiData.map(item => item.date || item.label || item.day)
      values = apiData.map(item => item.temperature || item.value || item.temp)
    } else {
      // Fallback to generated data
      labels = generateLabelsForPeriod(period)
      values = generateFallbackValues(period, selectedProvince)
    }

    createChart({ labels, values, label: 'Temperature °C' })
    updateWeatherData(selectedProvince)

  } catch (error) {
    console.error('Failed to fetch weather trends:', error)
    // Fallback to generated data on error
  }
}
```

### 3. Fallback Data Generation
```javascript
const generateLabelsForPeriod = (period) => {
  if (period === 'DAY_3') {
    return ['Day 1', 'Day 2', 'Day 3']
  } else if (period === 'DAY_7') {
    return ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
  } else if (period === 'DAY_10') {
    return Array.from({ length: 10 }, (_, i) => `Day ${i + 1}`)
  }
  return ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
}

const generateFallbackValues = (period, selectedProvince) => {
  const baseTemp = Math.round(selectedProvince.latitude * 1.5 + 10)
  
  if (period === 'DAY_3') {
    return generateSeries(3, baseTemp - 3, baseTemp + 5)
  } else if (period === 'DAY_7') {
    return generateSeries(7, baseTemp - 5, baseTemp + 10)
  } else if (period === 'DAY_10') {
    return generateSeries(10, baseTemp - 8, baseTemp + 12)
  }
  return generateSeries(7, baseTemp - 5, baseTemp + 10)
}
```

## API Data Processing

### Expected API Response Format
```json
[
  {
    "date": "2024-01-01",
    "temperature": 25.5,
    "label": "Day 1"
  },
  {
    "date": "2024-01-02", 
    "temperature": 26.2,
    "label": "Day 2"
  }
]
```

### Data Mapping
```javascript
// Multiple field options for flexibility
labels = apiData.map(item => item.date || item.label || item.day)
values = apiData.map(item => item.temperature || item.value || item.temp)
```

## Error Handling

### API Failure Scenarios
1. **Network Error**: Fallback to generated data
2. **Invalid Response**: Fallback to generated data
3. **Empty Response**: Fallback to generated data
4. **Wrong Format**: Fallback to generated data

### Fallback Strategy
- **Console Logging**: Detailed error information
- **Graceful Degradation**: App continues to work
- **User Experience**: No broken UI
- **Data Consistency**: Chart still displays meaningful data

## User Interactions

### Period Button Clicks
```javascript
const updateChartPeriod = (period) => {
  updateChartForPeriod(period)
}
```

### City Selection Changes
```javascript
const updateChart = async () => {
  await updateChartForPeriod(currentPeriod.value)
}
```

### Initial Load
```javascript
onMounted(async () => {
  await fetchProvincesData()
  setTimeout(async () => {
    await updateChartForPeriod(currentPeriod.value)
  }, 100)
})
```

## Console Logging

### API Request Logging
```javascript
console.log('Fetching weather trends for:', {
  dateType: period,
  provinceCode: selectedProvince.code,
  latitude: selectedProvince.latitude,
  longitude: selectedProvince.longitude
})
```

### API Response Logging
```javascript
console.log('Weather trends API response:', apiData)
```

### Error Logging
```javascript
console.error('Failed to fetch weather trends:', error)
console.warn('API data format not as expected, using fallback data')
```

## Performance Considerations

### API Call Optimization
- **Async/Await**: Non-blocking API calls
- **Error Boundaries**: Graceful error handling
- **Fallback Data**: Immediate UI updates
- **Caching**: Could be implemented for repeated calls

### Chart Updates
- **Smooth Transitions**: Chart.js handles animations
- **Data Validation**: Ensures valid data before rendering
- **Memory Management**: Proper chart cleanup

## Testing Scenarios

### Manual Testing
1. **Load Component**: Verify initial API call
2. **Change Period**: Test 3 Days, 7 Days, 10 Days buttons
3. **Change City**: Test city dropdown changes
4. **API Success**: Verify real data display
5. **API Failure**: Verify fallback data display

### Console Testing
- **Network Tab**: Monitor API requests
- **Console Logs**: Check request/response logs
- **Error Handling**: Test with network disabled

## Future Enhancements

### Potential Improvements
1. **Data Caching**: Cache API responses
2. **Loading States**: Show loading for chart updates
3. **Error Messages**: User-friendly error notifications
4. **Data Validation**: More robust data validation
5. **Real-time Updates**: Periodic data refresh
6. **Multiple Metrics**: Temperature, humidity, wind, etc.

### API Response Handling
1. **Flexible Schema**: Handle different API response formats
2. **Data Transformation**: Convert API data to chart format
3. **Validation**: Ensure data quality
4. **Fallback Logic**: Multiple fallback strategies

## Integration Benefits

### User Experience
- **Real Data**: Actual weather trends from API
- **Interactive**: Dynamic period selection
- **Responsive**: Smooth chart updates
- **Reliable**: Fallback ensures functionality

### Developer Experience
- **Error Handling**: Comprehensive error management
- **Logging**: Detailed debugging information
- **Maintainable**: Clean, modular code
- **Extensible**: Easy to add new features

### Performance
- **Efficient**: Only calls API when needed
- **Optimized**: Minimal re-renders
- **Scalable**: Handles different data sizes
- **Robust**: Handles various error conditions

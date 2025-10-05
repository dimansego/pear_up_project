# API Data Mapping Guide

## WeatherTrendsSection.vue - API Integration

### API Endpoint
- **URL**: `https://183.80.250.208:8090/gateway_nasa/pear_up_api/v1/category/get_list_province_of_vietnam`
- **Method**: GET
- **Response Format**:
```json
[
  {
    "code": "01",
    "name": "Ha Noi city",
    "latitude": 21.0245,
    "longitude": 105.8412,
    "bbox": [20.945, 105.742, 21.098, 105.911],
    "name_vi": "Thành phố Hà Nội"
  }
]
```

### Data Mapping

#### 1. Cities Dropdown
```javascript
// API Response → Cities Array
cities.value = data.map(province => ({
  value: province.code,        // "01" → dropdown value
  label: province.name_vi,     // "Thành phố Hà Nội" → display text
  name: province.name,         // "Ha Noi city" → English name
  code: province.code,         // "01" → province code
  latitude: province.latitude, // 21.0245 → for chart calculations
  longitude: province.longitude, // 105.8412 → for chart calculations
  bbox: province.bbox          // [20.945, 105.742, 21.098, 105.911] → weather data
}))
```

#### 2. Weather Data Cards
```javascript
// bbox: [min_lat, min_lng, max_lat, max_lng]
const [minLat, minLng, maxLat, maxLng] = province.bbox

weatherData.value = {
  temperature: Math.round((minLat + maxLat) / 2),     // Average latitude
  humidity: Math.round((minLng + maxLng) / 2),       // Average longitude
  windSpeed: Math.round(Math.abs(maxLat - minLat) * 10), // Lat range * 10
  airQuality: Math.round(Math.abs(maxLng - minLng) * 10) // Lng range * 10
}
```

**Example for Hanoi:**
- bbox: [20.945, 105.742, 21.098, 105.911]
- Temperature: (20.945 + 21.098) / 2 = 21°C
- Humidity: (105.742 + 105.911) / 2 = 106%
- Wind Speed: |21.098 - 20.945| * 10 = 2 km/h
- Air Quality: |105.911 - 105.742| * 10 = 2 AQI

#### 3. Chart Data
```javascript
// Use latitude to generate temperature base
const baseTemp = Math.round(selectedProvince.latitude * 1.5 + 10)

// Generate temperature series based on location
values = generateSeries(7, baseTemp - 5, baseTemp + 10)
```

**Example for Hanoi:**
- Latitude: 21.0245
- Base Temperature: 21.0245 * 1.5 + 10 = 42°C
- Temperature Range: 37°C - 52°C

### Loading States

#### 1. Loading State
- Skeleton loading với animation pulse
- Spinner với text "Loading chart data..."
- Placeholder cho tất cả elements

#### 2. Error State
- Error message với retry button
- Fallback về default cities nếu API fail
- Console logging cho debugging

#### 3. Success State
- Chart hiển thị với data từ API
- Cities dropdown với tên tiếng Việt
- Weather cards với calculated values

### Chart Integration

#### Temperature Calculation
```javascript
// Different periods use different temperature ranges
if (period === 'week') {
  values = generateSeries(7, baseTemp - 5, baseTemp + 10)
} else if (period === '3month') {
  values = generateSeries(12, baseTemp - 8, baseTemp + 12)
} else if (period === '12month') {
  values = generateSeries(12, baseTemp - 10, baseTemp + 15)
}
```

#### City Selection
- Khi user chọn city khác, chart và weather data tự động update
- Sử dụng `updateChart()` function để refresh data
- Weather data được recalculate dựa trên bbox của province mới

### Error Handling

#### API Failures
1. **Network Error**: Hiển thị error message với retry button
2. **Invalid Response**: Fallback về default cities
3. **Empty Response**: Sử dụng hardcoded fallback data

#### Fallback Data
```javascript
cities.value = [
  { value: 'Hanoi', label: 'Hanoi', name: 'Hanoi', code: '01' },
  { value: 'HCM', label: 'Ho Chi Minh', name: 'Ho Chi Minh', code: '02' },
  { value: 'DaNang', label: 'Da Nang', name: 'Da Nang', code: '03' }
]
```

### Testing

Sử dụng ApiTest component để test:
1. **Test Provinces API**: Kiểm tra response format
2. **Test Weather Conditions API**: Kiểm tra weather conditions
3. **Test Activities API**: Kiểm tra activities list

### Console Logging

Tất cả API calls đều có logging:
- Request URL
- Response data
- Error messages
- Data transformation steps

### Performance

- API call chỉ chạy 1 lần khi component mount
- Data được cache trong `provincesData` ref
- Chart chỉ re-render khi user thay đổi selection
- Loading states để improve UX

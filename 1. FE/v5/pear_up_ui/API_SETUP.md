# API Configuration Guide

## Cấu hình API cho PearUp Weather App

### 1. API Endpoint
- **Base URL**: `https://183.80.250.208:8090/gateway_nasa/pear_up_api`
- **Config File**: `src/config/api.js`

### 2. Available Endpoints

#### Weather Conditions
- **Endpoint**: `/weather-conditions`
- **Method**: GET
- **Description**: Lấy danh sách các điều kiện thời tiết được phân tích
- **Expected Response Format**:
```json
[
  {
    "icon": "fa-temperature-full",
    "title": "Temperature",
    "description": "Extreme hot and cold conditions",
    "color": "#ff6347"
  },
  {
    "icon": "fa-droplet", 
    "title": "Precipitation",
    "description": "Rain, snow, and wet conditions",
    "color": "#3498db"
  }
]
```

#### Weather Data
- **Endpoint**: `/weather-data`
- **Method**: GET
- **Parameters**: 
  - `location` (string): Địa điểm
  - `month` (string): Tháng
  - `day` (number): Ngày
- **Description**: Lấy dữ liệu thời tiết cho địa điểm và thời gian cụ thể

#### Risk Assessment
- **Endpoint**: `/risk-assessment`
- **Method**: POST
- **Body**:
```json
{
  "selectedActivities": ["hiking", "cycling"],
  "location": "Ho Chi Minh City",
  "month": "December",
  "day": 15
}
```

### 3. Cách sử dụng

#### Trong Component
```javascript
import { apiService } from '../config/api.js'

// Lấy weather conditions
const conditions = await apiService.getWeatherConditions()

// Lấy weather data
const weatherData = await apiService.getWeatherData('Ho Chi Minh City', 'December', 15)

// Lấy risk assessment
const riskData = await apiService.getRiskAssessment(
  new Set(['hiking', 'cycling']), 
  'Ho Chi Minh City', 
  'December', 
  15
)
```

### 4. Error Handling

API service đã được cấu hình với error handling tự động:
- **Network errors**: Hiển thị thông báo lỗi
- **Invalid response**: Fallback về default data
- **Timeout**: Retry mechanism

### 5. Testing

Sử dụng component `ApiTest.vue` để test API:
1. Mở trang web
2. Scroll xuống phần "API Test Component"
3. Click "Test Weather Conditions API"
4. Xem response trong console và UI

### 6. Fallback Data

Nếu API không hoạt động, ứng dụng sẽ sử dụng default data:
- Temperature
- Precipitation  
- Wind Speed
- Visibility

### 7. Loading States

Tất cả API calls đều có loading states:
- Skeleton loading cho WeatherConditionsSection
- Error states với retry button
- Success states với fade-in animation

### 8. CORS Configuration

Nếu gặp lỗi CORS, cần cấu hình server để allow:
- Origin: `http://localhost:5173` (development)
- Methods: GET, POST, OPTIONS
- Headers: Content-Type, Accept


# ActivitiesSection API Integration

## API Endpoint
- **URL**: `https://183.80.250.208:8090/gateway_nasa/pear_up_api/v1/category/get_list_activity`
- **Method**: GET
- **Expected Response Format**:
```json
[
  {
    "id": "hiking",
    "name": "Hiking",
    "icon": "fa-person-hiking",
    "affects": ["temperature", "precipitation", "wind", "visibility"]
  }
]
```

## Data Mapping

### API Response → Component Format
```javascript
activities.value = data.map(activity => ({
  id: activity.id || activity.code || activity.name?.toLowerCase().replace(/\s+/g, '_'),
  name: activity.name || activity.title || 'Unknown Activity',
  icon: activity.icon || getDefaultIcon(activity.name),
  affects: activity.affects || activity.weather_factors || ['temperature', 'precipitation']
}))
```

### Icon Mapping
```javascript
const iconMap = {
  'hiking': 'fa-person-hiking',
  'cycling': 'fa-person-biking',
  'photography': 'fa-camera',
  'camping': 'fa-campground',
  'beach': 'fa-umbrella-beach',
  'running': 'fa-person-running',
  'fishing': 'fa-fish',
  'gardening': 'fa-seedling',
  'sports': 'fa-futbol',
  'picnic': 'fa-utensils',
  'climbing': 'fa-mountain',
  'kayaking': 'fa-water',
  'swimming': 'fa-person-swimming',
  'tennis': 'fa-table-tennis-paddle-ball',
  'golf': 'fa-golf-ball-tee',
  'soccer': 'fa-futbol',
  'basketball': 'fa-basketball',
  'volleyball': 'fa-volleyball',
  'badminton': 'fa-table-tennis-paddle-ball'
}
```

## UI States

### 1. Loading State
- **Skeleton Loading**: 12 placeholder cards với animation pulse
- **Elements**: Icon placeholder, title placeholder, description placeholder, tags placeholder
- **Animation**: Smooth pulse effect

### 2. Error State
- **Error Message**: Hiển thị lỗi API với retry button
- **Fallback**: Sử dụng default activities nếu API fail
- **Retry Functionality**: Click retry để gọi lại API

### 3. Success State
- **Dynamic Activities**: Hiển thị activities từ API
- **Interactive Cards**: Click để select/deselect activities
- **Visual Feedback**: Selected state với blue gradient và check icon
- **Animation**: Staggered animation delay cho mỗi card

## Component Features

### Activity Selection
```javascript
const toggleActivity = (activityId) => {
  if (selectedActivities.value.has(activityId)) {
    selectedActivities.value.delete(activityId)
  } else {
    selectedActivities.value.add(activityId)
  }
  emit('activities-changed', selectedActivities.value)
}
```

### Weather Factors Display
- Mỗi activity hiển thị các weather factors mà nó bị ảnh hưởng
- Tags với gradient background và hover effects
- Responsive layout với flex-wrap

### Activity Descriptions
```javascript
const descriptions = {
  hiking: 'Explore nature trails and mountain paths',
  cycling: 'Bike rides through scenic routes',
  photography: 'Capture beautiful outdoor moments',
  camping: 'Overnight outdoor adventures',
  beach: 'Relaxing by the water',
  running: 'Cardio workouts in fresh air',
  fishing: 'Peaceful time by the water',
  gardening: 'Tending to plants and flowers',
  sports: 'Active outdoor games',
  picnic: 'Dining in nature',
  climbing: 'Scale rock formations',
  kayaking: 'Paddle through waters'
}
```

## Error Handling

### API Failures
1. **Network Error**: Hiển thị error message với retry button
2. **Invalid Response**: Fallback về default activities
3. **Empty Response**: Sử dụng hardcoded fallback data

### Fallback Data
```javascript
const defaultActivities = [
  {
    id: 'hiking',
    name: 'Hiking',
    icon: 'fa-person-hiking',
    affects: ['temperature', 'precipitation', 'wind', 'visibility']
  },
  // ... 11 more default activities
]
```

## Performance Optimizations

### Loading Strategy
- API call chỉ chạy 1 lần khi component mount
- Data được cache trong `activities` ref
- Loading states để improve UX

### Animation Performance
- Staggered animation delays (index * 0.05s)
- CSS transitions thay vì JavaScript animations
- Optimized hover effects với transform và opacity

## Console Logging

Tất cả API operations đều có logging:
- Request initiation
- Response data
- Error messages
- Data transformation steps
- Fallback usage

## Integration với Parent Component

### Events
- `activities-changed`: Emit khi user select/deselect activities
- Data format: `Set<string>` chứa activity IDs

### Props
- Không có props, component tự quản lý state

### Usage trong App.vue
```vue
<ActivitiesSection 
  ref="activitiesSection" 
  @activities-changed="handleActivitiesChanged"
/>
```

## Testing

### Manual Testing
1. **Load Component**: Kiểm tra loading state
2. **API Success**: Verify activities hiển thị từ API
3. **API Failure**: Verify fallback data và error state
4. **Activity Selection**: Test select/deselect functionality
5. **Responsive Design**: Test trên different screen sizes

### Console Testing
- Mở DevTools Console
- Xem API request logs
- Verify data transformation
- Check error handling

## Future Enhancements

### Potential Improvements
1. **Caching**: Implement local storage caching
2. **Pagination**: Handle large activity lists
3. **Search/Filter**: Add search functionality
4. **Categories**: Group activities by type
5. **Favorites**: Remember user preferences
6. **Analytics**: Track activity selection patterns

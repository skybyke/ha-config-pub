# Notification Packages

This directory contains self-contained notification packages organized by category.

## Folder Structure

### 📱 family_care/
Family-related notifications and reminders
- `notification_medicine_morning.yaml` - Morning medicine reminder (8:00 AM weekdays, 9:30 AM weekends)
- `notification_medicine_evening.yaml` - Daily evening medicine reminder at 8:00 PM
- `notification_bedtime_charging.yaml` - Bedtime device charging reminder at 8:30 PM
- `notification_chromebook_charging.yaml` - Chromebook charging reminder at 8:30 PM (school nights only)
- `notification_dog_feeding.yaml` - Dog feeding reminders (9 AM weekdays, 10 AM weekends, 7 PM daily)

### 🏠 household/
Household maintenance and chores
- `notification_garbage_reminders.yaml` - Garbage day reminders (Sunday evening + Monday morning)
- `notification_ev_charging.yaml` - EV charging reminder when Eva arrives home with <40% battery

### ⚠️ safety/
Critical safety and device alerts
- `notification_watch_battery_critical.yaml` - Critical battery alert for Child's watch (<5%)

## Naming Convention

All notification packages follow this naming pattern:
```
notification_[category]_[description].yaml
```

## Package Structure

Each package is self-contained and includes:
- **Input Booleans** - State tracking entities
- **Scripts** - Notification sending logic
- **Automations** - Triggers and response handlers
- **Optional Sensors** - Status display entities

## Testing

Test individual notifications:
```yaml
service: script.[script_name]_reminder
```

Example:
```yaml
service: script.morning_medicine_reminder
service: script.evening_medicine_reminder
service: script.bedtime_charging_reminder
```
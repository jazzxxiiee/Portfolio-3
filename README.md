# Portfolio-3
#### =========================================================
## Portfolio 3: Functions
### Jabez Dan Lloyd O. Llanera - BS Chemical Engineering 1A
### Title: Environmental Hazard Monitoring System
#### =========================================================
```python
print("===== ENVIRONMENTAL HAZARD MONITORING SYSTEM =====\n")
```
#### HAZARD LEGEND
```python
print("=============== HAZARD LEGEND ===============")
print("HEAT INDEX LEGEND")
print("50 and above  - EXTREME HEAT DANGER")
print("40 - 49       - HIGH HEAT WARNING")
print("30 - 39       - MODERATE HEAT")
print("Below 30      - SAFE TEMPERATURE\n")

print("WATER LEVEL LEGEND")
print("90 cm and above - CRITICAL FLOOD WARNING")
print("70 - 89 cm      - HIGH FLOOD RISK")
print("50 - 69 cm      - MODERATE FLOOD RISK")
print("Below 50 cm     - NORMAL WATER LEVEL")
print("==============================================\n")
```
##### Function to compute heat index
```python
def compute_heat_index(temperature, humidity):

    heat_index = temperature + (0.05 * humidity)

    return heat_index
```
##### Function to evaluate flood risk
```python
def evaluate_water_level(water_level):

    if water_level >= 90:
        return "CRITICAL FLOOD WARNING"

    elif water_level >= 70:
        return "HIGH FLOOD RISK"

    elif water_level >= 50:
        return "MODERATE FLOOD RISK"

    else:
        return "NORMAL WATER LEVEL"
```
##### Function to evaluate heat condition
```python
def evaluate_heat_condition(heat_index):

    if heat_index >= 50:
        return "EXTREME HEAT DANGER"

    elif heat_index >= 40:
        return "HIGH HEAT WARNING"

    elif heat_index >= 30:
        return "MODERATE HEAT"

    else:
        return "SAFE TEMPERATURE"
```
##### Function to determine overall environmental status
```python
def overall_status(flood_status, heat_status):

    if flood_status == "CRITICAL FLOOD WARNING" and heat_status == "EXTREME HEAT DANGER":
        return "NATIONAL EMERGENCY STATUS"

    elif flood_status == "HIGH FLOOD RISK" or heat_status == "HIGH HEAT WARNING":
        return "LOCAL EMERGENCY ALERT"

    elif flood_status == "MODERATE FLOOD RISK":
        return "COMMUNITY MONITORING REQUIRED"

    else:
        return "ENVIRONMENT STABLE"
```
##### Function to display final monitoring report
```python
def display_report( location, temperature, humidity, water_level, heat_index, flood_status, heat_status,environment_status):

    print("\n=============== MONITORING REPORT ===============")
    print("Location               :", location)
    print("Temperature            :", temperature, "°C")
    print("Humidity               :", humidity, "%")
    print("Water Level            :", water_level, "cm")
    print("Computed Heat Index    :", round(heat_index, 2))
    print("Flood Status           :", flood_status)
    print("Heat Condition         :", heat_status)
    print("Overall Status         :", environment_status)
    print("=================================================")
```
#### USER INPUT
```python
location = input("Enter monitoring location: ")
temperature = float(input("Enter temperature (°C): "))
humidity = float(input("Enter humidity percentage: "))
water_level = float(input("Enter water level (cm): "))
```
#### FUNCTION CALLS
```python
heat_index = compute_heat_index(temperature, humidity)
flood_status = evaluate_water_level(water_level)
heat_status = evaluate_heat_condition(heat_index)
environment_status = overall_status(flood_status, heat_status)
```
#### DISPLAY FINAL REPORT
```python
display_report(location, temperature, humidity, water_level, heat_index, flood_status, heat_status,environment_status)
```

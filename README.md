# 🏥 Medical Appointment Analysis

This project analyzes patterns in patient attendance for medical appointments, focusing on demographic and behavioral factors that influence **no-shows**.  
The dataset includes information such as gender, age, neighborhood, and medical conditions (hypertension, diabetes, etc.) for patients scheduled for appointments.

---

## 📊 Project Overview

The purpose of this analysis is to understand what factors affect whether a patient shows up for their medical appointment.  
By studying relationships between variables like age, gender, scholarship status, and chronic diseases, this project aims to uncover actionable insights that healthcare facilities can use to improve attendance rates.

---

## 🧰 Tools & Libraries Used

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**

---

## 🧩 Data Cleaning & Preparation

- Converted date-time columns (`ScheduledDay`, `AppointmentDay`) into standard formats using `pd.to_datetime()`.
- Handled missing data (none found in this dataset).
- Renamed columns for clarity and consistency.
- Created categorical groupings for **age**, **gender**, and **appointment weekdays**.
- Generated visualizations using Seaborn to identify distribution patterns.

---

## 📈 Key Findings

- **Gender:**  
  Female patients have taken more appointments than male patients.

- **Age Groups:**  
  The ratio of *No-show* and *Show* is almost equal across all age groups,  
  except for **Age 0** and **Age 1**, which show an **80 % attendance rate** each.

- **Neighbourhood:**  
  Each neighbourhood exhibits approximately **80 % attendance**.

- **Scholarship:**  
  There are **99 666 patients without a scholarship**, and around **80 %** attended their appointments.  
  Of **21 801 patients with a scholarship**, about **75 %** attended.

- **Hypertension:**  
  Out of **88 726 patients without hypertension**, roughly **78 %** attended.  
  Among **21 801 hypertensive patients**, about **85 %** attended.

- **Diabetes:**  
  Of **102 584 non-diabetic patients**, about **80 %** attended.  
  Of **7 943 diabetic patients**, roughly **83 %** attended.

- **SMS Reminder:**  
  **75 045 patients** who did **not** receive an SMS had an **84 %** attendance rate.  
  **35 482 patients** who received an SMS had a lower **72 %** attendance rate.

- **Appointment Days:**  
  No appointments are scheduled on **Sunday**, and **Saturday** appointments are much fewer compared to weekdays.

---

## 💡 Insights & Interpretation

- Communication strategy (SMS reminders) may not always lead to improved attendance; timing and message content should be reviewed.  
- Chronic disease management programs may encourage higher follow-up rates.  
- Scheduling and neighborhood factors have limited variation — patient demographics appear to play a stronger role.

---

## 📁 File Structure


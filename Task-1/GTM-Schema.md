# GTM Event Schema – OrthoNow

## Overview

This document defines the Google Tag Manager (GTM) event tracking implementation for OrthoNow's website. The goal is to enable accurate measurement of user interactions, optimize paid marketing campaigns, and improve conversion tracking using Google Analytics 4 (GA4).

---

## Event Tracking Schema

| Event Name | GTM Trigger | Parameters | GA4 Report / Audience |
|------------|-------------|------------|------------------------|
| booking_step_complete | Custom Event | step_number, step_name, clinic_location, specialty | Funnel Exploration |
| booking_completed | Custom Event | booking_id, clinic_location, specialty, booking_status | Conversions |
| consultation_form_submitted | Form Submit | patient_name, phone_number, lead_source, page_type | Lead Generation |
| call_now_click | Click Trigger | phone_number, page_location, clinic_location | Call Tracking |
| whatsapp_click | Link Click | page_location, campaign, device_type | Engagement |
| patient_guide_download | Form Submit + File Download | guide_name, patient_name, phone_number | Lead Magnet |
| clinic_page_view | Page View | clinic_location, city, page_type | Location Performance |
| blog_scroll_25 | Scroll Depth | article_title, scroll_percent, category | User Engagement |
| blog_scroll_50 | Scroll Depth | article_title, scroll_percent, category | Engagement |
| blog_scroll_75 | Scroll Depth | article_title, scroll_percent, category | Engaged Users |
| blog_scroll_100 | Scroll Depth | article_title, scroll_percent, category | Content Performance |
---

# Booking Funnel Tracking

The appointment booking flow consists of three steps:

1. Select Clinic Location & Specialty
2. Enter Patient Details
3. Confirm Booking

Each step pushes a custom `dataLayer` event to Google Tag Manager. GTM listens for these custom events and forwards them to GA4.

## Step 1 – Clinic & Specialty Selected

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain"
}
```

### GTM Trigger

- Trigger Type: Custom Event
- Event Name: booking_step_complete

### GA4 Event

booking_step_complete

---

## Step 2 – Patient Details Entered

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "patient_name": "Rajat",
  "phone_number": "9876543210",
  "preferred_date": "2026-07-15"
}
```

### GTM Trigger

- Trigger Type: Custom Event
- Event Name: booking_step_complete

### GA4 Event

booking_step_complete

---

## Step 3 – Booking Confirmed

```json
{
  "event": "booking_completed",
  "step_number": 3,
  "booking_status": "Confirmed",
  "booking_id": "ORTHO-100245",
  "clinic_location": "Indiranagar"
}
```

### GTM Trigger

- Trigger Type: Custom Event
- Event Name: booking_completed

### GA4 Conversion Event

booking_completed

---

## GA4 Funnel Exploration

The following funnel would be configured inside GA4:

Step 1 → booking_step_complete (step_number = 1)

↓

Step 2 → booking_step_complete (step_number = 2)

↓

Step 3 → booking_completed

GA4 Funnel Exploration will display the number of users progressing through each stage and highlight drop-off between steps. This helps identify friction points in the booking flow and optimize the user journey.

---

# Google Ads Conversion Import

The primary conversion imported into Google Ads will be:

## Conversion Event

**booking_completed**

### Why this conversion?

Although users interact with several elements on the website (Call Now, WhatsApp, Patient Guide Download, Blog Reads), the **booking_completed** event represents the highest-intent user action and directly aligns with OrthoNow's business objective of generating confirmed consultation appointments.

Using **booking_completed** as the primary Google Ads conversion provides several advantages:

- Measures actual appointment bookings rather than intermediate engagement.
- Improves Smart Bidding optimization by focusing on high-quality leads.
- Reduces noise from low-intent interactions.
- Provides a reliable Cost per Appointment (CPA) metric.
- Enables better campaign optimization and budget allocation.

---

# GTM Architecture

```

User Interaction

↓

Frontend Website

↓

window.dataLayer.push()

↓

Google Tag Manager

↓

Google Analytics 4

↓

Google Ads Conversion

↓

Marketing Dashboard

```

---

# Developer Implementation Notes

Google Tag Manager cannot automatically detect progress through a custom multi-step booking form.

The frontend developer must explicitly implement **window.dataLayer.push()** at every booking step.

Example:

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  patient_name: "Rajat",
  phone_number: "9876543210"
});
```

Google Tag Manager listens for these custom events using a **Custom Event Trigger**, maps the parameters to GA4 Event Parameters, and sends them to Google Analytics 4.

---

# Outcome

This implementation enables:

- Complete booking funnel visibility
- Funnel drop-off analysis
- Google Ads conversion optimization
- Audience creation in GA4
- Remarketing based on user behaviour
- Accurate healthcare lead attribution
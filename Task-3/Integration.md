# Integration Design – OrthoNow Consultation Landing Page

## End-to-End Integration Architecture

The consultation landing page will use a lightweight JavaScript frontend with a secure backend API built using Node.js. When a patient submits the consultation form, the frontend validates the input and sends the request to the backend over HTTPS. The backend acts as the central integration layer to securely communicate with HubSpot, Karix WhatsApp Business API, and Google Ads Conversion Tracking.

### Integration Flow

Patient submits the consultation form

↓

Landing Page (HTML + JavaScript)

↓

HTTPS POST Request

↓

Node.js Backend API

↓

Search HubSpot Contact by Phone Number

↓

Contact Exists?

→ Yes → Update Contact

→ No → Create New Contact

↓

Store Lead Information

↓

Trigger Karix WhatsApp API

↓

Send Google Ads Conversion

↓

Return Success Response

---

## HubSpot Integration

I would use the **HubSpot CRM Contacts API** instead of the embedded HubSpot form or third-party automation tools like Zapier or Make.

The backend first searches HubSpot using the **Search API** with the phone number as the lookup field. If a matching contact already exists, the backend updates the existing record. Otherwise, it creates a new contact.

The following properties are stored:

- Name
- Phone Number
- Clinic Preference
- Source = Google Ads – Consultation Landing Page
- Lead Status = New Enquiry

Using the API provides better control, improved security, centralized logging, and easier error handling.

---

## WhatsApp Confirmation

Once HubSpot successfully stores the lead, the backend immediately calls the **Karix WhatsApp Business API** to send a confirmation message.

The message contains:

- Patient Name
- Consultation Confirmation
- Thank-you message
- Contact number
- Expected callback time

The WhatsApp API is triggered only after the CRM operation succeeds to ensure messages are sent only for valid enquiries.

---

## Google Ads Conversion Tracking

After a successful HubSpot operation, the backend records the **consultation_form_submitted** conversion event. This allows Google Ads Smart Bidding to optimize campaigns based on actual consultation enquiries instead of simple page visits or button clicks.

---

# Biggest Failure Point

The biggest challenge is **HubSpot contact deduplication**.

By default, HubSpot deduplicates contacts using **email addresses**, not phone numbers. Since this landing page only collects Name and Phone, duplicate contacts could be created for the same patient.

To solve this, the backend first performs a **Search Contacts API** request using the phone number. If the phone number already exists, the contact is updated instead of creating a duplicate record.

This ensures a clean CRM and accurate reporting.

---

# WhatsApp SLA (Within 2 Minutes)

Several issues could delay WhatsApp delivery:

- HubSpot API timeout
- Karix API downtime
- Network failures
- API rate limiting
- Backend server errors

To maintain the 2-minute SLA:

- Queue outgoing WhatsApp requests.
- Retry failed requests with exponential backoff.
- Log every API request and response.
- Monitor failures using CloudWatch (or similar monitoring tools).
- Configure alerts for repeated failures.
- Store failed requests in a retry queue or dead-letter queue for later processing.

This architecture ensures reliable lead capture, accurate CRM records, timely patient communication, and effective conversion tracking for marketing campaigns.
# Email Configuration Guide

## Overview

NAVMOPO-YAGRO61 project uses **Supabase Edge Functions** + **Resend API** to send email notifications when users submit forms.

## Architecture

```
User fills form → Frontend (emailService.ts) → Supabase Edge Function → Resend API → Email to yagro61@mail.ru
                                                                        ↓
                                                                   Auto-reply to user (if email provided)
```

## Setup Steps

### 1. Create Resend Account

1. Go to [https://resend.com](https://resend.com)
2. Sign up for a free account (100 emails/day free tier)
3. Verify your domain or use the default `onboarding@resend.dev` sender
4. Get your API key from [https://resend.com/api-keys](https://resend.com/api-keys)

### 2. Deploy Supabase Edge Function

```bash
# Install Supabase CLI if not already installed
npm install -g supabase

# Login to Supabase
supabase login

# Link your project (use your Supabase project ref)
supabase link --project-ref <YOUR_PROJECT_REF>

# Set the Resend API key as a secret
supabase secrets set RESEND_API_KEY=re_your_actual_key_here

# Deploy the function
supabase functions deploy send-email
```

### 3. Verify Function is Running

```bash
# Check function logs
supabase functions logs send-email --tail
```

### 4. Test Email Sending

You can test the function directly via curl:

```bash
curl -X POST "https://YOUR_PROJECT_REF.supabase.co/functions/v1/send-email" \
  -H "Authorization: Bearer YOUR_SUPABASE_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "callback",
    "data": {
      "name": "Test User",
      "phone": "+7 (999) 123-45-67",
      "time": "morning"
    }
  }'
```

## Email Templates

### Callback Request Email
- **Subject:** 🔔 Новая заявка на звонок от [Name]
- **Content:** Name, Phone, Preferred Time
- **Trigger:** User clicks "Заказать звонок" button in header

### Contact Form Email
- **Subject:** ✉️ Новая заявка на выезд специалиста от [Name]
- **Content:** Name, Phone, Email, Region, Equipment, Systems, Message
- **Trigger:** User submits "Закажите выезд специалиста" form on Contact page

## Troubleshooting

### Emails Not Sending

1. **Check Resend API Key:**
   ```bash
   supabase secrets list
   ```
   Make sure `RESEND_API_KEY` is set.

2. **Check Function Logs:**
   ```bash
   supabase functions logs send-email --tail
   ```
   Look for errors in the output.

3. **Verify Domain:**
   If using a custom domain in Resend, make sure DNS records are properly configured.

4. **Check Resend Dashboard:**
   Go to [https://resend.com/emails](https://resend.com/emails) to see if emails were sent/failed.

### CORS Errors

If you see CORS errors in browser console:
- The Edge Function already has CORS headers configured
- Make sure you're using the correct Supabase URL in `.env`

## Cost Estimation

- **Resend Free Tier:** 100 emails/day = 3,000 emails/month
- **Resend Paid Plan:** $20/month for 50,000 emails
- **Supabase Edge Functions:** First 500,000 invocations free, then $2 per million

For a typical landing page with ~10-20 form submissions per day, **free tier is sufficient**.

## Security Notes

- ✅ API keys are stored as Supabase secrets (never in code)
- ✅ Frontend uses anonymous key (safe to expose)
- ✅ Service role key stays on server side
- ✅ CORS properly configured for your domain
- ✅ Rate limiting handled by Resend

## Future Enhancements

Consider adding:
- Database logging of all form submissions
- Admin dashboard to view submissions
- Auto-reply emails to users
- SMS notifications via Twilio
- Integration with CRM (HubSpot, Salesforce, etc.)

# Formspree Email Setup

## Current Configuration

Emails submitted through the "Notify Me" form will be sent to: **wadams0923@gmail.com**

## How It Works

1. User enters their email on the coming soon page
2. Form submits to Formspree (free service)
3. Formspree forwards the email to: wadams0923@gmail.com
4. You receive a notification with the subscriber's email

## First-Time Setup Required

**IMPORTANT**: The first time someone submits the form, you need to verify your email:

1. When the first person signs up, Formspree will send a verification email to **wadams0923@gmail.com**
2. Open that email and click the verification link
3. After verification, all future submissions will work automatically

## Formspree Form ID

- Form endpoint: `https://formspree.io/f/xjkvkwwb`
- This is already configured in `index.html`

## Email Format You'll Receive

Each signup will send you an email like:

```
From: Formspree <noreply@formspree.io>
To: wadams0923@gmail.com
Subject: New submission from dirtytarheelfiz.com

email: customer@example.com
```

## Free Tier Limits

Formspree free tier includes:
- ✅ 50 submissions per month
- ✅ Unlimited forms
- ✅ Email notifications
- ✅ Spam filtering

If you need more than 50 signups/month, upgrade to Formspree paid plan or switch to a different solution.

## Alternative Solutions (Future)

If you outgrow Formspree, consider:
1. **AWS Lambda + SES**: Send emails via AWS
2. **Mailchimp API**: Automatically add to mailing list
3. **Google Sheets**: Log signups to a spreadsheet
4. **Custom backend**: Build your own email handler

## Testing

To test the form:
1. Open your deployed site
2. Enter a test email
3. Submit the form
4. Check wadams0923@gmail.com for the verification email (first time only)
5. After verification, test again to confirm it works

## Backup

All emails are also stored in browser localStorage as a backup. To view them:
1. Open browser console (F12)
2. Type: `localStorage.getItem('dtf_subscribers')`
3. You'll see a JSON array of all submitted emails

---

**Note**: Remember to verify the Formspree email the first time someone signs up!

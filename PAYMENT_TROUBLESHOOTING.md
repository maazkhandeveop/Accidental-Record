# Payment Troubleshooting Guide

## Understanding Payment Intent Status: "requires_payment_method"

When a payment intent has the status `requires_payment_method`, it means:

1. ✅ **Payment intent was created successfully**
2. ❌ **Payment was never completed**
3. 🔄 **Customer can retry the payment**

## Common Causes

### 1. User Abandonment
- Customer filled out the form but didn't complete payment
- Customer closed browser/tab before submitting
- Customer got distracted and forgot to finish

### 2. Payment Method Issues
- Card was declined by bank
- Insufficient funds
- Expired card
- Incorrect card details (CVC, expiry date, etc.)
- Card not supported for online payments

### 3. Technical Issues
- Network connectivity problems
- Browser compatibility issues
- Stripe service temporarily unavailable
- JavaScript errors preventing form submission

### 4. Security/Fraud Prevention
- Bank's fraud detection blocked the transaction
- 3D Secure authentication failed
- Rate limiting due to multiple attempts

## How to Resolve

### For Customers
1. **Try Again**: Simply go back to the website and complete the payment again
2. **Use Different Card**: If one card fails, try another payment method
3. **Check Card Details**: Ensure all card information is correct
4. **Contact Bank**: If card is being declined, contact the bank to authorize online payments

### For Support Team
1. **Check Payment Status**: Use the admin endpoint `/api/check-payment-status?paymentIntentId=pi_xxx`
2. **Look for Error Details**: Check the `last_payment_error` field in the payment intent
3. **Send Reminder**: If customer abandoned, send a friendly reminder email
4. **Provide Support**: Help customers with payment method issues

## Admin Tools

### Check Payment Status
```bash
GET /api/check-payment-status?paymentIntentId=pi_3RyiUtFjKDgkZ1CV1ikEvWkS
```

### Webhook Monitoring
The webhook endpoint `/api/webhook` will log:
- Payment successes
- Payment failures with error details
- Payment cancellations
- Abandoned payments (requires_payment_method)

## Error Code Reference

| Error Code | Meaning | Solution |
|------------|---------|----------|
| `card_declined` | Bank declined the transaction | Try different card or contact bank |
| `insufficient_funds` | Not enough money on card | Use different payment method |
| `expired_card` | Card has expired | Use different card |
| `incorrect_cvc` | Wrong security code | Check and re-enter CVC |
| `processing_error` | Stripe couldn't process | Try again in a few minutes |
| `rate_limit_error` | Too many attempts | Wait before trying again |

## Prevention Strategies

### 1. Better UX
- Clear error messages
- Retry buttons
- Progress indicators
- Mobile-friendly design

### 2. Payment Method Options
- Multiple card types
- Alternative payment methods (PayPal, etc.)
- Saved payment methods for returning customers

### 3. Communication
- Clear pricing display
- Security badges and trust indicators
- Support contact information
- FAQ section

### 4. Technical Improvements
- Robust error handling
- Retry mechanisms
- Webhook monitoring
- Payment status tracking

## Monitoring Dashboard

Consider implementing a dashboard to track:
- Payment success rates
- Common failure reasons
- Abandonment rates
- Customer support tickets related to payments

## Support Scripts

### When Customer Reports Payment Issues

1. **Get Payment Intent ID** from customer or logs
2. **Check Status** using admin endpoint
3. **Identify Issue** based on error codes
4. **Provide Solution** based on error type
5. **Follow Up** to ensure resolution

### Example Support Response

"Hi [Customer Name],

I can see that your payment wasn't completed successfully. The system shows that your card was declined. This could be due to:

- Insufficient funds
- Bank security restrictions
- Incorrect card details

Please try again with a different payment method, or contact your bank to authorize online payments.

If you continue to have issues, please let me know and I'll be happy to help further.

Best regards,
[Your Name]"

## Environment Variables Required

Make sure these are set in your Vercel environment:

```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

## Testing

Use Stripe's test cards for development:
- Success: `4242424242424242`
- Decline: `4000000000000002`
- Insufficient funds: `4000000000009995`
- Expired card: `4000000000000069`
- Lost/Stolen card: `4000000000009987`
# Contact Form Setup Guide

## Overview
This implementation adds a functional contact form to your portfolio that sends emails using PHP. The form includes client-side and server-side validation, success/error messages, and a modern user experience.

## Files Modified/Created

### New Files:
- `send_mail.php` - PHP backend for handling form submission and sending emails

### Modified Files:
- `index.html` - Updated contact form with proper names and structure
- `css/styles.css` - Added styles for message display and loading states
- `js/script.js` - Added JavaScript for form handling and AJAX submission

## Setup Instructions

### 1. Update Email Address
In `send_mail.php`, change the email address on line 58:
```php
$to = 'myemail@example.com'; // Change this to your actual email address
```

### 2. Server Requirements
- PHP 7.0 or higher
- Mail server configured (SMTP or local mail server)
- Web server with PHP support (Apache, Nginx, etc.)

### 3. Testing the Form
1. Upload all files to your web server
2. Ensure `send_mail.php` is in the same directory as `index.html`
3. Test the form by filling out all required fields
4. Check your email for the test message

## Features

### Form Validation
- **Name**: Required, minimum 2 characters, letters and spaces only
- **Email**: Required, valid email format
- **Mobile**: Optional, validates phone number format
- **Subject**: Required, minimum 5 characters
- **Message**: Required, minimum 10 characters

### User Experience
- Real-time form validation
- Loading state during submission
- Success/error messages with auto-hide
- Form reset on successful submission
- Smooth scrolling to messages
- Responsive design maintained

### Security Features
- Input sanitization and validation
- CORS headers for cross-origin requests
- Proper HTTP status codes
- Error handling and logging

## Troubleshooting

### Common Issues:

1. **Emails not sending**: Check your server's mail configuration
2. **Form not submitting**: Ensure PHP is enabled on your server
3. **CORS errors**: Verify the PHP file is on the same domain
4. **Validation errors**: Check browser console for JavaScript errors

### Alternative Email Solutions:

If the `mail()` function doesn't work on your server, you can use PHPMailer:

1. Install PHPMailer via Composer or download manually
2. Replace the mail sending code in `send_mail.php` with PHPMailer implementation
3. Configure SMTP settings for your email provider

## Customization

### Styling
- Message colors and styling can be modified in `css/styles.css`
- Loading animation can be customized
- Form layout remains unchanged from your original design

### Validation Rules
- Modify validation rules in `send_mail.php` as needed
- Add additional fields by updating both PHP and HTML

### Email Template
- Customize the email body format in `send_mail.php`
- Add HTML formatting for better email appearance

## Security Notes
- Always validate and sanitize user inputs
- Consider implementing rate limiting for spam prevention
- Use HTTPS in production for secure data transmission
- Regularly update PHP and dependencies

## Support
For issues or questions, check your server's error logs and browser console for debugging information.

# Quick Start Guide

Get started with the Onurix API Postman Collection in 5 minutes!

## Step 1: Import the Collection

1. Open Postman
2. Click **Import** (top left corner)
3. Paste this URL and click **Import**:
   ```
   https://raw.githubusercontent.com/onurixlatam/postman/main/Onurix-API.postman_collection.json
   ```

## Step 2: Configure Your Credentials

1. In Postman, click **Vault** in the footer (bottom right corner).
2. Click **Add secret** and create these two secrets:
   - `onurix_client_id` = Your Client ID from the Onurix panel
   - `onurix_key` = Your API Key from the Onurix panel
3. Every request in the collection reads them as `{{vault:onurix_client_id}}` and `{{vault:onurix_key}}`.

> Secrets in the Postman Vault are stored encrypted on your computer and are never synced to the Postman cloud or shared with your team.

## Step 3: Test Your First Request

Let's check your account balance:

1. Expand the **Onurix API** collection
2. Open the **General** folder
3. Click on **Get Balance**
4. Click **Send** button
5. You should see your credit balance in the response!

## Step 4: Send Your First SMS

1. Open the **SMS** folder
2. Click on **Send SMS**
3. In the request body, update:
   - `phone`: Your test phone number (e.g., `573001234567`)
   - `sms`: Your message text
4. Click **Send**
5. Check your phone for the SMS!

## Common Phone Number Format

- **Colombia**: 573001234567
- **Mexico**: 525512345678
- **Argentina**: 541112345678
- **Chile**: 56912345678
- **Peru**: 51912345678

Always use international format (country code + number, no + sign).

## What's Next?

- Explore other endpoints in the collection
- Read the [full README](README.md) for detailed documentation
- Visit [docs.onurix.com](https://docs.onurix.com/) for API reference
- Check out our [SDKs](https://github.com/onurixlatam) for your programming language

## Need Help?

- **Email**: soporte@onurix.com
- **Website**: [onurix.com](https://onurix.com)

## Troubleshooting

### Issue: "Unauthorized" error
**Solution**: Check that the vault secrets `onurix_client_id` and `onurix_key` exist, have valid credentials,. Also confirm that your IP is registered in the Onurix panel (**Seguridad API**).

### Issue: "Invalid phone number" error
**Solution**: Ensure phone numbers are in international format without the + sign (e.g., 573001234567).

### Issue: Environment variables not working
**Solution**: Make sure you've selected the environment from the dropdown in the top-right corner of Postman.

---

Happy testing! 🚀

# Testing

## Test Setup

This project does not have a dedicated testing framework configured. The application is a simple single-page React app focused on license key generation.

## Manual Testing

To verify the application works correctly:

1. Run `npm run dev` to start the development server
2. Open `http://localhost:5173` in your browser
3. Enter an email address (e.g., `test@example.com`)
4. Click "Generate" or press Enter
5. Verify the license key follows the format: `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX` (25 characters with hyphens)

## Expected Behavior

- Empty email input should not generate a license
- Same email always produces the same license key
- Copy buttons should copy email and license to clipboard
- VS Code installation instructions are displayed in the Instructions section
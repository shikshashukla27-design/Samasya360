# SAMASYA360: Campus Complaint Management

## Run locally
    npm install
    npm run dev

To test QR codes on a phone: use the same Wi-Fi, open the QR codes page (it uses your computer's network address automatically) and scan.
On Windows, allow Node.js through the firewall if the phone can't connect.

## Publish (Vercel)
1. Upload this folder to a GitHub repository.
2. On vercel.com choose Add New > Project and import it (Vite is detected automatically).
3. Optional, for Gemini AI: create a key in Google AI Studio and add the environment variable `GEMINI_API_KEY`, then redeploy.
4. Open the live site, go to QR codes, and print codes from there.

Without a key, or on a static host, the built-in smart match gives suggestions.

## Limits to know
- Complaints are saved in each browser only. A report sent from a student's phone does NOT appear on the admin's device. Real campus use needs a shared database.
- The Admin switch has no login; anyone can use it.
- `/api/analyze` is public. Set a usage limit on your key.

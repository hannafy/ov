# 🔧 ZeQuoz System - Troubleshooting Guide

## 🐛 Common Issues and Solutions

---

## ❌ Login Issues

### Problem: "بريد إلكتروني أو كلمة مرور غير صحيحة" (Invalid email or password)

**Causes:**
- User doesn't exist in Supabase Auth
- Wrong password
- Email not verified
- Typo in credentials

**Solutions:**

1. **Check if user exists**
   - Go to: https://app.supabase.com/project/aqrtkrvexvgcbpkmbnxu
   - Click: **Authentication** > **Users**
   - Look for your email in the list

2. **Create the user if missing**
   - Click: **Create User**
   - Enter email and password
   - Make sure to remember the password!

3. **Verify email is correct**
   - Check for typos
   - Ensure email is lowercase
   - Try with exact email you used in Supabase

4. **Check browser console**
   - Press: **F12** or **Right-click > Inspect**
   - Look for error messages in **Console** tab
   - Screenshot any errors

---

## 📊 Data Not Appearing

### Problem: Added data but it's not showing

**Causes:**
- Data not synced to Supabase
- RLS policies blocking access
- Data only in localStorage
- Browser cache issue

**Solutions:**

1. **Force refresh data**
   ```
   Press: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
   This clears cache and reloads
   ```

2. **Check if data saved to Supabase**
   - Go to Supabase Console
   - Click: **Table Editor**
   - Look for your data in the tables
   - Example: clients, tasks, leads, etc.

3. **Check RLS Policies**
   ```sql
   -- In Supabase SQL Editor, run:
   SELECT * FROM pg_policies 
   WHERE tablename = 'clients';
   ```

4. **Clear browser storage and login again**
   - Press: **F12** > **Application** > **Local Storage**
   - Find: **zequoz_db**
   - Delete it
   - Refresh page
   - Log in again

---

## 🔐 Authentication Errors

### Problem: Can't sign out / weird auth state

**Solution:**
```javascript
// Open browser console (F12)
// Paste this code:
localStorage.clear();
sessionStorage.clear();
location.reload();
```

Then create a new account and log in again.

---

## 💾 Data Not Syncing

### Problem: Changes made in app but not appearing in Supabase

**Causes:**
- Internet connection lost
- Supabase credentials invalid
- RLS policies too restrictive
- Rate limiting

**Solutions:**

1. **Check internet connection**
   - Open any website to verify
   - Check browser DevTools Network tab

2. **Verify RLS policies**
   - Go to: Supabase Console > Authentication > Row Level Security
   - Make sure policies allow authenticated users

3. **Check console for errors**
   - Press: **F12** > **Console** tab
   - Look for red error messages starting with `[v0]`
   - Copy full error message

4. **Manually trigger sync**
   - Make a small change in the app
   - Look at browser console for `[v0] Data synced` message
   - Check Supabase table directly

---

## 🌐 Connection Issues

### Problem: "Failed to fetch" or "Network error"

**Causes:**
- Supabase project paused
- No internet
- CORS issues
- Firewall blocking

**Solutions:**

1. **Check Supabase status**
   - Visit: https://status.supabase.com/
   - Look for any outages

2. **Check your internet**
   - Open: https://google.com
   - If it doesn't load, you have no internet

3. **Check if Supabase project is active**
   - Go to: Supabase Dashboard
   - Look at project status
   - If paused, click to resume

4. **Check CORS settings**
   - In Supabase: **Project Settings** > **API**
   - Look for CORS settings
   - Your domain should be allowed

---

## 📱 Browser Issues

### Problem: Features not working / weird display

**Solutions:**

1. **Try a different browser**
   - Chrome/Edge: Most reliable
   - Firefox: Also good
   - Safari: May have issues

2. **Clear browser cache**
   ```
   Chrome: Ctrl+Shift+Delete (Windows)
   Mac: Cmd+Shift+Delete
   ```

3. **Check browser console for errors**
   - F12 > Console tab
   - Look for any red error messages

4. **Update your browser**
   - Check for updates
   - Restart browser

---

## ⚡ Performance Issues

### Problem: App is slow / laggy

**Solutions:**

1. **Close unnecessary tabs**
   - Each tab uses memory
   - Close other applications

2. **Clear browser cache**
   - F12 > Application > Local Storage
   - Delete old data

3. **Check your internet speed**
   - Visit: https://speedtest.net/
   - Need at least 1 Mbps

4. **Check for large data**
   - If you have 1000+ records
   - App might slow down
   - Consider archiving old data

---

## 🗄️ Database Issues

### Problem: Database error / SQL errors in console

**Solutions:**

1. **Check table exists**
   - Go to Supabase > Table Editor
   - Look for: clients, tasks, leads, notes, etc.
   - If missing, run the SQL schema

2. **Check RLS policies**
   ```sql
   -- Run in Supabase SQL Editor:
   SELECT * FROM pg_policies 
   WHERE tablename IN ('clients', 'tasks', 'leads');
   ```

3. **Check user permissions**
   - Make sure user is authenticated
   - Check user has required role
   - Look at policy definitions

4. **Test with SQL directly**
   - In Supabase SQL Editor:
   ```sql
   SELECT * FROM clients LIMIT 1;
   ```
   - If this works, issue is with app code
   - If this fails, issue is with database

---

## 📋 RLS Policy Problems

### Problem: "Policy violation" or "Permission denied"

**Solution:**

The default policies allow all authenticated users. If you see this error:

1. **Check user is authenticated**
   - Should see username in top-right
   - Check browser console for login message

2. **Verify policies exist**
   ```sql
   -- In Supabase SQL Editor:
   SELECT * FROM pg_policies;
   ```

3. **If policies missing, create them**
   ```sql
   CREATE POLICY "auth_all" ON clients 
   FOR ALL TO authenticated 
   USING (true) 
   WITH CHECK (true);
   ```

---

## 🎯 Features Not Working

### Chat doesn't work
1. Refresh page
2. Check if messages table exists
3. Make sure you're logged in as different user to test

### Language/Theme not saving
1. Clear localStorage: `localStorage.clear()`
2. Log in again
3. Change theme/language
4. Try different browser

### Admin features hidden
1. Check user is marked as admin
   ```sql
   SELECT is_admin FROM profiles 
   WHERE id = 'YOUR_USER_ID';
   ```
2. Update if needed:
   ```sql
   UPDATE profiles 
   SET is_admin = true 
   WHERE id = 'YOUR_USER_ID';
   ```
3. Log out and log in again

---

## 🔍 Debugging Tips

### Enable detailed logging
```javascript
// In browser console:
// Add this to see all API calls
const originalFetch = window.fetch;
window.fetch = async (...args) => {
  console.log('[v0] API Call:', args[0]);
  const result = await originalFetch(...args);
  console.log('[v0] Response:', result.status);
  return result;
};
```

### Check what's in localStorage
```javascript
// In browser console:
console.log(JSON.parse(localStorage.getItem('zequoz_db')));
```

### Check Supabase connection
```javascript
// In browser console:
await supabase.auth.getUser().then(console.log);
```

### Check all data
```javascript
// In browser console:
console.log('DB Object:', DB);
console.log('Clients:', DB.clients);
console.log('Tasks:', DB.tasks);
console.log('Current User:', DB.session.currentUser);
```

---

## 📞 Getting Help

### Step 1: Gather Information
- [ ] What error message do you see?
- [ ] What browser and version?
- [ ] What did you do before error?
- [ ] Any messages in console (F12)?

### Step 2: Check Supabase Logs
- Go to: Supabase Console
- Click: **Logs** or **Database** 
- Look for errors

### Step 3: Check Browser Console
- Press: **F12** > **Console**
- Look for errors starting with `[v0]`
- Right-click error > Copy to clipboard

### Step 4: Try Reset
- Clear localStorage
- Clear browser cache
- Logout and login again
- Try different browser

---

## ✅ Verification Checklist

Use this to verify everything is working:

```
□ Can open index.html in browser
□ Login screen appears
□ Can create user in Supabase Auth
□ Can log in with email/password
□ Dashboard appears after login
□ Can add a client
□ Can add a task
□ Data appears in Supabase Console
□ Can switch theme (dark/light)
□ Can change language (En/Ar)
□ Can logout and login again
```

If any are failing, check the relevant section above.

---

## 📊 Database Health Check

Run this SQL in Supabase to verify everything:

```sql
-- Check all tables exist
SELECT tablename FROM pg_tables 
WHERE schemaname = 'public' 
ORDER BY tablename;

-- Check RLS is enabled
SELECT tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname = 'public' 
AND tablename LIKE '%clients%';

-- Count records
SELECT 
  (SELECT COUNT(*) FROM clients) as clients_count,
  (SELECT COUNT(*) FROM tasks) as tasks_count,
  (SELECT COUNT(*) FROM leads) as leads_count,
  (SELECT COUNT(*) FROM notes) as notes_count;

-- Check authenticated users
SELECT id, email, created_at FROM auth.users;
```

---

## 🚀 Quick Recovery Steps

If everything is broken:

1. **Clear everything**
   ```javascript
   // In browser console:
   localStorage.clear();
   sessionStorage.clear();
   ```

2. **Refresh page**
   - Press: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)

3. **Create new user**
   - In Supabase Console
   - New email and password

4. **Log in with new credentials**

5. **Try adding a simple item** (like a note)

6. **Check if it appears in Supabase**

If item appears in Supabase, system is working!

---

**Remember**: 
- ✅ Check console (F12) first
- ✅ Verify data in Supabase directly
- ✅ Try different browser
- ✅ Clear cache and try again
- ✅ Check internet connection

**Most issues are solved by one of these steps!** 🎯

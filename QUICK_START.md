# ZeQuoz System - Quick Start Guide

## 🚀 Getting Started in 5 Minutes

### Step 1: Open the Application
Open the `index.html` file in your web browser.

### Step 2: Create Your First User
1. Go to your Supabase Dashboard
2. Click on **Authentication** > **Users**
3. Click **Create User** button
4. Enter your email and password
5. Click **Create User**

### Step 3: Make User Admin (Optional)
In Supabase Console, go to **SQL Editor** and run:

```sql
INSERT INTO profiles (id, name, username, role, is_admin)
SELECT id, 'Your Name', email, 'Administrator', true
FROM auth.users 
WHERE email = 'your-email@example.com'
ON CONFLICT (id) DO UPDATE 
SET is_admin = true, role = 'Administrator';
```

### Step 4: Log In
- Email: Your email address
- Password: Your password

### Step 5: Start Using!
You're ready to manage your business with ZeQuoz!

---

## 📊 Credentials Summary

```
Supabase URL: https://aqrtkrvexvgcbpkmbnxu.supabase.co
Public Key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

> ⚠️ **Important**: The public key is safely embedded in the HTML file. 
> Never share your private/service key publicly.

---

## 🎯 Core Features

| Feature | Description |
|---------|------------|
| **Dashboard** | Central hub with KPIs and quick stats |
| **CRM** | Complete client management system |
| **Ads Manager** | Campaign and budget tracking |
| **Media Plan** | 30-day media strategy planning |
| **Team** | Team member management |
| **Tasks** | Task assignment and tracking |
| **Sales** | Lead pipeline and lead tracking |
| **Content** | Content management by type/platform |
| **Goals** | Business and personal goal tracking |
| **Chat** | Real-time team messaging |
| **Admin** | System settings and organization info |

---

## 💡 Pro Tips

1. **Data Backup**: Data syncs automatically to Supabase
2. **Offline**: Works offline using localStorage
3. **Mobile Friendly**: Responsive design works on all devices
4. **Languages**: Supports English & Arabic (RTL)
5. **Themes**: Toggle between Dark and Light modes

---

## 🔑 API Endpoints Used

```
GET/POST   /rest/v1/clients
GET/POST   /rest/v1/ads
GET/POST   /rest/v1/tasks
GET/POST   /rest/v1/leads
GET/POST   /rest/v1/notes
GET/POST   /rest/v1/team_members
GET/POST   /rest/v1/content_items
GET/POST   /rest/v1/goals
GET/POST   /rest/v1/messages
```

---

## 🆘 Common Issues

| Issue | Solution |
|-------|----------|
| Can't log in | Check email exists in Supabase Users |
| Data not saving | Check internet connection & RLS policies |
| See blank screen | Open browser DevTools (F12) and check console |
| Need more users | Create them in Supabase Auth Console |

---

## 📱 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

---

## 🎓 Learning Resources

- **Supabase Docs**: https://supabase.com/docs
- **PostgreSQL Docs**: https://www.postgresql.org/docs/
- **REST API Guide**: https://supabase.com/docs/guides/api

---

**Version**: 1.0  
**Last Updated**: 2024  
**Status**: ✅ Ready for Production

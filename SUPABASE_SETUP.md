# ZeQuoz System - Supabase Integration Guide

## ✅ Setup Complete!

Your ZeQuoz System is now fully integrated with Supabase. Here's everything you need to know:

## 📋 Database Schema

The following tables have been created in your Supabase database:

- **profiles** - User profiles linked to Supabase Auth
- **clients** - Client/customer information
- **ads** - Ad campaigns and sets
- **media_plan** - Media planning (30-day schedule)
- **team_members** - Team member information
- **tasks** - Task management
- **leads** - Sales leads
- **content_items** - Content management
- **goals** - Business and personal goals
- **notes** - Notes and observations
- **messages** - Chat messages between users
- **org_settings** - Organization settings

## 🔐 Authentication

### Default Admin Account
Your system uses Supabase Authentication. To create your first admin account:

1. Open the application
2. Go to your Supabase Console
3. Navigate to **Authentication > Users**
4. Create a new user with:
   - Email: your email
   - Password: your secure password
5. After creating the user, go to **SQL Editor** in Supabase
6. Run this query to set the user as admin:

```sql
UPDATE profiles 
SET is_admin = true, role = 'Administrator'
WHERE id = 'USER_ID_HERE';
```

(Replace USER_ID_HERE with the actual user ID from the profiles table)

### Signing In
- Use your email and password to sign in
- Your profile information will be automatically loaded from Supabase

## 🔄 Data Synchronization

### Automatic Sync
- When you make changes in the app (add clients, tasks, leads, etc.), they are automatically synced to Supabase
- Data is saved to both localStorage (for offline access) and Supabase (for cloud backup)

### Manual Refresh
- Pull the latest data from Supabase whenever you need
- The app loads your data on login

## 📱 Using the Application

### Dashboard
- View your business statistics
- See pending money, revenue, and client metrics
- Access daily notes and quick tasks

### CRM (Client Management)
- Add, edit, and manage clients
- Track client information, lead scores, budgets, and revenue
- Filter clients by status (Active/Inactive/Lead)

### Ads Manager
- Create and manage ad campaigns
- Track budget allocation and performance
- Mark winning campaigns

### Media Plan
- Plan your 30-day media strategy
- Allocate daily budgets and content
- Define objectives for each day

### Team Management
- Add team members and assign roles
- Track team member status and contact info

### Tasks
- Create and assign tasks
- Set priorities (High/Medium/Low)
- Track task status

### Sales Pipeline
- Manage leads and their status
- Track lead sources

### Content Management
- Organize content by type and platform
- Track content status (Idea/In Progress/Done)

### Goals
- Set business and personal goals
- Track progress toward targets
- Use emoji icons for easy identification

### Personal Dashboard
- Track daily prayers (Fajr, Dhuhr, Asr, Maghrib, Isha)
- Track Quran reading progress
- Log charitable acts and amounts
- Weekly progress tracking

### Chat
- Communicate with team members
- Real-time messaging system

### Admin Panel
- Manage system settings
- Update theme and language
- View and edit organization details

## 🎨 Settings

### Theme
- Dark mode (default)
- Light mode

### Language
- English
- العربية (Arabic) - RTL support

### Update Pending Money
- Edit the pending payment amount in settings

## 🔗 Integration Details

### API Configuration
- **URL**: `https://aqrtkrvexvgcbpkmbnxu.supabase.co`
- **Public Key**: Already configured in the HTML file

### Row Level Security (RLS)
- All authenticated users can read and write to all tables
- You can customize RLS policies in Supabase Console for more security

## 💾 Data Backup

Your data is stored in:
1. **Supabase Database** (primary cloud storage)
2. **localStorage** (browser cache for offline access)
3. **GitHub** (optional, if GitHub integration is configured)

## 🚀 Deployment

To deploy this application:

1. **Static Hosting** (Recommended)
   - Upload the HTML file to any static hosting service
   - Vercel, Netlify, GitHub Pages, AWS S3, etc.

2. **Local Development**
   - Open the `index.html` file directly in your browser
   - Or use a local server (Python, Node.js, etc.)

## ⚙️ Troubleshooting

### Login Issues
- Verify the email exists in your Supabase Auth
- Check password is correct
- Look at browser console for error messages

### Data Not Syncing
- Check your internet connection
- Verify Supabase is accessible
- Check browser console for errors
- Ensure Row Level Security (RLS) policies allow your user

### Missing Data
- Try refreshing the page
- Check localStorage hasn't been cleared
- Verify data exists in Supabase database

## 📚 Useful Links

- **Supabase Dashboard**: https://app.supabase.com/
- **Your Project**: https://app.supabase.com/project/aqrtkrvexvgcbpkmbnxu
- **Supabase Docs**: https://supabase.com/docs

## 🔒 Security Notes

1. Keep your Supabase credentials secret
2. Use strong passwords for your account
3. Enable 2FA in Supabase if available
4. Regularly backup your data
5. Review RLS policies for sensitive data

## 🎯 Next Steps

1. Create your admin account in Supabase
2. Log in to the application
3. Start adding your business data
4. Customize settings and language preferences
5. Share with your team and start collaborating

---

**Created**: 2024
**System**: ZeQuoz Business Management System
**Database**: Supabase PostgreSQL

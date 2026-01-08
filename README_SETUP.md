# AI Chatbot Setup Guide

## 🚀 Features

- **Real-time AI Chat**: Powered by Lovable AI (Google Gemini 2.5 Flash)
- **User Authentication**: Email/password authentication with automatic profile creation
- **FAQ Management**: Admin panel to add, edit, and delete FAQs
- **Analytics Dashboard**: Track users, conversations, and satisfaction ratings
- **Context-Aware Responses**: AI uses FAQs as context for better answers
- **Secure Architecture**: Row-level security policies protect all data

## 📋 Prerequisites

- Lovable Cloud enabled (✅ Already configured)
- Lovable AI enabled (✅ Already configured)

## 🔑 Setting Up Your First Admin User

To access the admin dashboard, you need to manually assign admin role to your first user:

1. **Sign up** for a new account at `/auth`
2. **Go to Backend** (Cloud tab in Lovable)
3. Navigate to **Database** → **user_roles** table
4. Find your user's record
5. Change the `role` field from `user` to `admin`
6. Save the changes

Now you can access:
- `/admin` - FAQ Management
- `/admin/analytics` - Analytics Dashboard

## 🎯 How It Works

### Authentication Flow
1. Users sign up with email/password
2. Profile automatically created in `profiles` table
3. Default `user` role assigned in `user_roles` table
4. Session persists across page reloads

### Chat Flow
1. User sends a message
2. Message saved to `messages` table
3. All messages sent to Lovable AI via edge function
4. AI receives FAQ context from database
5. AI response saved and displayed

### Admin Features
- **FAQ Management**: Create categorized FAQs that the AI uses as context
- **Analytics**: View total users, conversations, messages, and satisfaction ratings
- **Secure Access**: Only users with `admin` role can access admin routes

## 🛡️ Security Features

- **RLS Policies**: All tables protected with row-level security
- **JWT Authentication**: Secure token-based auth
- **Input Validation**: Zod schema validation on all forms
- **Role-Based Access**: Separate admin and user permissions
- **No Client-Side Secrets**: All API keys stored server-side

## 🔧 Database Schema

- `profiles` - User information
- `user_roles` - Role assignments (admin/user)
- `conversations` - Chat sessions
- `messages` - Individual messages
- `faqs` - FAQ knowledge base
- `chat_analytics` - Usage metrics

## 📝 API Endpoints

- `POST /functions/v1/chat` - Send message and get AI response
  - Public endpoint (no JWT required)
  - Rate limited
  - Returns JSON response

## 🎨 Design System

The app uses a professional blue color scheme with:
- Custom chat message styling
- Smooth transitions
- Responsive design
- Semantic color tokens

## 🚀 Deployment

1. All changes deploy automatically
2. Edge functions deploy instantly
3. Frontend requires clicking "Update" in publish dialog

## 📚 Technologies Used

- **Frontend**: React + TypeScript + Tailwind CSS
- **Backend**: Lovable Cloud (Supabase)
- **AI**: Lovable AI (Google Gemini 2.5 Flash)
- **Database**: PostgreSQL with RLS
- **Auth**: Supabase Auth

## 🐛 Troubleshooting

### Can't access admin panel
- Ensure your user has `admin` role in `user_roles` table

### AI responses not working
- Check Lovable AI credits in Settings → Workspace → Usage
- Verify edge function deployed successfully

### Authentication issues
- Make sure auto-confirm email is enabled (it is by default)
- Check session in browser dev tools

## 📖 Academic Documentation

For your final year project documentation:

- **SRS**: Database schema, RLS policies, user flows documented above
- **Architecture**: React frontend → Edge Functions → Lovable AI + PostgreSQL
- **Security**: RLS, JWT, input validation, role-based access
- **Testing**: Test all CRUD operations, auth flows, and AI responses
- **Deployment**: Automatic via Lovable Cloud

## 🎓 Project Highlights

This implementation demonstrates:
- Full-stack TypeScript development
- Modern React patterns (hooks, context)
- Secure authentication and authorization
- AI integration best practices
- Database design with proper relationships
- Row-level security implementation
- RESTful API design
- Real-time data handling

## 💡 Tips

1. Test with multiple users to see RLS in action
2. Add sample FAQs to improve AI responses
3. Monitor analytics to track usage
4. Consider adding conversation export feature
5. Add user feedback/rating system

---

Built with ❤️ using Lovable - Full-stack development made simple!
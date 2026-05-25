# Business Nexus Final Demo Guide

## 1) Demo Objectives (30 sec)
- Show an end-to-end founder-investor workflow in a single platform.
- Highlight milestone modules: Calendar, Video Calls, Document Chamber, Payments, Security/2FA.
- Prove responsive UX and guided onboarding.

## 2) Demo Setup Checklist (2 min)
- Run app: `npm run dev`
- Open: `http://localhost:5173/login`
- Use Entrepreneur demo credentials and OTP `123456`.
- Keep second browser tab ready for investor route checks.

## 3) Live Demo Flow (8-10 min)

### A. Security and Access (1.5 min)
- Login with role selection and OTP verification.
- Show role-based redirect to entrepreneur dashboard.
- Mention password strength meter in Register/Reset pages.

### B. Guided Walkthrough (1 min)
- On first authenticated load, Joyride tour appears.
- Click through major modules: Dashboard, Messages, Video Calls, Calendar, Payments, Documents/Deals.

### C. Scheduling + Meetings (1.5 min)
- Open Calendar.
- Add/update availability slot.
- Send and respond to a meeting request.
- Return to dashboard and show confirmed meeting card.

### D. Video Calling (1 min)
- Open Video Calls.
- Start/End call controls.
- Toggle mic/video and demo screen share option.

### E. Document Chamber (1.5 min)
- Open Documents.
- Upload and preview contract file.
- Draw signature in signature pad.
- Change status labels: Draft -> In Review -> Signed.

### F. Payments (1.5 min)
- Open Payments.
- Show wallet balance.
- Run deposit/withdraw/transfer simulations.
- Trigger funding flow (Investor -> Entrepreneur).
- Highlight transaction history table and status tracking.

### G. Role Experience (1 min)
- Switch to investor route.
- Show startup discovery, meetings, and wallet summary.
- Confirm role guards prevent cross-dashboard misuse.

## 4) Responsive Testing Notes (1 min)
- Mobile: navigation collapses to menu and keeps full module access.
- Tablet: content stacks cleanly and cards avoid overflow.
- Desktop: full top navigation and sidebar for rapid navigation.

## 5) Suggested Closing (20 sec)
- Business Nexus now provides a complete investor-entrepreneur collaboration demo stack.
- Core workflows are integrated, role-aware, responsive, and presentation-ready.

## 6) Backup Plan If Anything Fails
- If media permissions fail, continue with UI state transitions in Video Calls.
- If localStorage data is noisy, clear site storage and relogin.
- If route state is stale, refresh page and rerun the guided tour.

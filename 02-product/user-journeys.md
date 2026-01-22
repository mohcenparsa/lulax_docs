# LulaX User Journeys

## Overview

This document outlines the complete user journeys for all LulaX user types, including athletes, gym admins, corporate wellness managers, and brands. Each journey includes detailed flows, touchpoints, and success criteria.

---

## 1. Athlete User Journey

### Journey Overview
An athlete connects their wearable device, completes workouts, checks in at gyms, receives verified credentials, and unlocks rewards.

### End-to-End Journey

```mermaid
sequenceDiagram
    participant A as Athlete
    participant AX as LulaX App
    participant W as Wearable
    participant G as Gym
    participant AI as AI Service
    participant BC as Blockchain
    participant M as Marketplace

    Note over A: Discovery & Onboarding
    A->>AX: Discover app (gym referral/app store)
    A->>AX: Sign up (email/phone)
    AX->>BC: Create smart wallet (account abstraction)
    A->>AX: Connect wearable (Apple Health/Google Fit)
    AX->>W: Request OAuth permission
    W->>AX: Grant access (select data scopes)
    AX->>A: Onboarding complete

    Note over A: First Workout
    A->>W: Complete workout
    W->>AX: Sync health data (HR, steps, duration)
    alt Traditional Flow
        A->>G: Visit gym, scan QR code
        G->>AX: Confirm check-in
        AX->>AI: Submit for verification
    else Agent Flow (Future)
        A->>AX: "Verify my workout from this morning"
        AX->>AX: Agent processes request
        AX->>G: Auto check-in via agent
        AX->>AI: Submit for verification
    end
    AI->>AI: Verify (HR + motion + QR check-in)
    AI->>AX: Return verification score (0.92)
    AX->>BC: Mint SBT credential
    BC->>AX: SBT issued
    AX->>A: Notification: "Workout Verified! 🎉"

    Note over A: Building Consistency
    loop Daily for 30 days
        A->>W: Daily workout
        W->>AX: Sync data
        A->>G: Gym check-in
        AX->>AI: Verify workout
        alt Verified
            AX->>BC: Mint SBT
            AX->>A: Update streak counter
        end
    end

    Note over A: Achievement Unlocked
    AX->>A: "30-Day Consistency Badge Earned!"
    AX->>BC: Mint achievement SBT
    AX->>M: Check available rewards
    M->>A: Show brand rewards
    A->>M: Claim reward (discount code)
    M->>A: Reward delivered

    Note over A: Sharing Credentials
    A->>AX: View credentials dashboard
    AX->>A: Show all SBTs
    A->>AX: Share credential (employer/insurer)
    AX->>A: Generate verifiable link
```

### Detailed Touchpoints

#### 1. Discovery & Onboarding (Days 1-2)

**Touchpoints**:
- Gym recommendation or app store discovery
- App download and installation
- Account creation (email/phone)
- Wallet creation (automatic, gasless)
- Wearable connection (OAuth flow)
- Data scope selection (privacy-first)

**Success Criteria**:
- ✅ Account created in <2 minutes
- ✅ Wearable connected successfully
- ✅ User understands data sharing
- ✅ Onboarding completion rate >80%

**Pain Points Addressed**:
- Complex wallet setup → Automatic wallet creation
- Privacy concerns → Clear data scope selection
- Technical complexity → Simple OAuth flow

#### 2. First Workout (Day 3)

**Touchpoints**:
- Workout completion (wearable tracks)
- Data sync to LulaX
- Gym QR code check-in
- Verification processing
- SBT minting
- Success notification

**Success Criteria**:
- ✅ Workout verified in <5 minutes
- ✅ SBT minted successfully
- ✅ User receives notification
- ✅ First verification success rate >90%

**Pain Points Addressed**:
- Verification delays → Fast AI processing
- Gas fees → Gasless UX (account abstraction)
- Technical complexity → Seamless experience

#### 3. Building Consistency (Days 4-33)

**Touchpoints**:
- Daily workout tracking
- Automatic data sync
- Gym check-ins
- Verification and SBT minting
- Streak counter updates
- Progress visualization

**Success Criteria**:
- ✅ 70% of users maintain 30-day streak
- ✅ Average 3 workouts per week
- ✅ Verification success rate >90%
- ✅ User engagement (daily active users)

**Pain Points Addressed**:
- Motivation → Gamification, streaks
- Forgetting to check in → Push notifications
- Data sync issues → Automatic sync

#### 4. Achievement Unlocked (Day 34)

**Touchpoints**:
- Achievement notification
- Badge display
- Achievement SBT minting
- Rewards marketplace access
- Reward claiming
- Reward fulfillment

**Success Criteria**:
- ✅ Achievement notification delivered
- ✅ User views rewards marketplace
- ✅ 50% of users claim at least one reward
- ✅ Reward fulfillment <24 hours

**Pain Points Addressed**:
- Lack of recognition → Achievement badges
- No rewards → Brand marketplace
- Delayed rewards → Fast fulfillment

#### 5. Sharing Credentials (Ongoing)

**Touchpoints**:
- Credentials dashboard
- SBT display and details
- Share functionality
- Verifiable link generation
- Third-party verification

**Success Criteria**:
- ✅ Users can view all credentials
- ✅ Share functionality works
- ✅ Verifiable links are accessible
- ✅ 30% of users share credentials

**Pain Points Addressed**:
- No way to prove achievements → Verifiable credentials
- Privacy concerns → User-controlled sharing
- Technical complexity → Simple share flow

---

## 2. Gym Admin Journey

### Journey Overview
A gym admin sets up LulaX, manages member verification, reviews flagged events, and analyzes member engagement.

### End-to-End Journey

```mermaid
sequenceDiagram
    participant G as Gym Admin
    participant AX as LulaX Portal
    participant S as Sales Team
    participant M as Members
    participant AI as AI Service
    participant BC as Blockchain

    Note over G: Onboarding
    S->>G: Sales call, demo
    G->>AX: Sign up for account
    AX->>G: Setup wizard
    G->>AX: Configure gym details
    G->>AX: Generate QR codes
    AX->>G: QR codes ready

    Note over G: Member Onboarding
    G->>M: Announce LulaX to members
    M->>AX: Members sign up
    AX->>G: Member list updates
    G->>AX: View member dashboard

    Note over G: Daily Operations
    loop Daily
        M->>AX: Members check in, workouts verified
        AX->>AI: Verification processing
        AI->>AX: Return results
        alt Flagged for Review
            AX->>G: Notification: Flagged verification
            G->>AX: Review verification details
            G->>AX: Approve or reject
            alt Approved
                AX->>BC: Mint SBT
            end
        end
    end

    Note over G: Analytics & Reporting
    G->>AX: View analytics dashboard
    AX->>G: Show member engagement metrics
    G->>AX: Export reports
    AX->>G: Generate PDF report
```

### Detailed Touchpoints

#### 1. Sales & Onboarding (Week 1)

**Touchpoints**:
- Sales call and product demo
- Pricing discussion
- Contract signing
- Account setup
- Gym configuration
- QR code generation
- Team training

**Success Criteria**:
- ✅ Account setup in <1 day
- ✅ QR codes generated and deployed
- ✅ Team trained on platform
- ✅ Onboarding completion rate >90%

**Pain Points Addressed**:
- Complex setup → Streamlined onboarding
- Lack of training → Comprehensive training
- Technical issues → Dedicated support

#### 2. Member Onboarding (Week 2)

**Touchpoints**:
- Member announcement (email, in-gym)
- Member sign-up process
- Member list management
- Member engagement tracking

**Success Criteria**:
- ✅ 30% of members sign up in first month
- ✅ Member list is accurate
- ✅ Members understand the platform
- ✅ Member onboarding completion >80%

**Pain Points Addressed**:
- Low adoption → Clear value proposition
- Member confusion → Training materials
- Technical barriers → Simple sign-up

#### 3. Daily Operations (Ongoing)

**Touchpoints**:
- Member check-ins
- Verification processing
- Flagged event notifications
- Review and approval workflow
- Member support

**Success Criteria**:
- ✅ <5% of verifications flagged
- ✅ Review time <48 hours
- ✅ Approval rate >80%
- ✅ Member satisfaction >4/5

**Pain Points Addressed**:
- Too many flags → Improved AI accuracy
- Review delays → Streamlined workflow
- Member complaints → Quick support

#### 4. Analytics & Reporting (Monthly)

**Touchpoints**:
- Analytics dashboard access
- Member engagement metrics
- Report generation
- Data export
- Performance review

**Success Criteria**:
- ✅ Dashboard loads in <2 seconds
- ✅ Reports generated successfully
- ✅ Data accuracy >95%
- ✅ Gym uses data for decisions

**Pain Points Addressed**:
- Lack of insights → Comprehensive analytics
- Data accuracy → Reliable verification
- Report complexity → Simple exports

---

## 3. Corporate Wellness Journey

### Journey Overview
A corporate wellness manager integrates LulaX, sets up wellness programs, monitors employee participation, and generates compliance reports.

### End-to-End Journey

```mermaid
sequenceDiagram
    participant C as Corporate Manager
    participant AX as LulaX
    participant HR as HR System
    participant E as Employees
    participant AI as AI Service
    participant BC as Blockchain

    Note over C: Integration Setup
    C->>AX: Sign up for corporate account
    AX->>C: Integration setup wizard
    C->>HR: Connect HR system (API)
    HR->>AX: Employee data sync
    AX->>C: Integration complete

    Note over C: Program Configuration
    C->>AX: Configure wellness program rules
    AX->>C: Set verification requirements
    C->>AX: Define rewards/incentives
    AX->>C: Program ready

    Note over C: Employee Onboarding
    C->>E: Announce wellness program
    E->>AX: Employees sign up
    AX->>HR: Sync employee participation
    C->>AX: View employee dashboard

    Note over C: Program Monitoring
    loop Monthly
        E->>AX: Employees complete workouts
        AX->>AI: Verify workouts
        AX->>BC: Mint credentials
        AX->>C: Update participation metrics
        C->>AX: View compliance dashboard
    end

    Note over C: Reporting
    C->>AX: Generate compliance report
    AX->>C: Export PDF report
    C->>HR: Share report with HR/leadership
```

### Detailed Touchpoints

#### 1. Integration Setup (Week 1-2)

**Touchpoints**:
- Sales call and demo
- Contract signing
- HR system integration
- Employee data sync
- Program configuration
- Testing and validation

**Success Criteria**:
- ✅ Integration complete in <2 weeks
- ✅ Employee data synced accurately
- ✅ Program configured correctly
- ✅ Testing successful

**Pain Points Addressed**:
- Complex integration → API documentation, support
- Data sync issues → Automated sync, validation
- Configuration complexity → Setup wizard

#### 2. Program Configuration (Week 2)

**Touchpoints**:
- Program rules setup
- Verification requirements
- Rewards/incentives configuration
- Employee communication templates

**Success Criteria**:
- ✅ Program rules configured
- ✅ Verification requirements set
- ✅ Rewards configured
- ✅ Communication templates ready

**Pain Points Addressed**:
- Rule complexity → Simple configuration
- Lack of flexibility → Customizable rules
- Communication → Pre-built templates

#### 3. Employee Onboarding (Week 3-4)

**Touchpoints**:
- Program announcement
- Employee sign-up
- Onboarding emails
- Training materials
- Support channels

**Success Criteria**:
- ✅ 40% of employees sign up in first month
- ✅ Onboarding completion >80%
- ✅ Employee satisfaction >4/5
- ✅ Support tickets <5% of users

**Pain Points Addressed**:
- Low adoption → Clear value, incentives
- Confusion → Training materials
- Technical issues → Support channels

#### 4. Program Monitoring (Monthly)

**Touchpoints**:
- Participation dashboard
- Compliance metrics
- Employee engagement data
- Alerts and notifications

**Success Criteria**:
- ✅ Dashboard accessible 24/7
- ✅ Metrics updated in real-time
- ✅ Alerts delivered promptly
- ✅ Data accuracy >95%

**Pain Points Addressed**:
- Lack of visibility → Comprehensive dashboard
- Data delays → Real-time updates
- Missing alerts → Automated notifications

#### 5. Reporting (Quarterly)

**Touchpoints**:
- Report generation
- Compliance data export
- ROI analysis
- Leadership presentation

**Success Criteria**:
- ✅ Reports generated successfully
- ✅ Compliance data accurate
- ✅ ROI calculated
- ✅ Leadership presentation ready

**Pain Points Addressed**:
- Manual reporting → Automated reports
- Data accuracy → Verified data
- ROI calculation → Built-in analytics

---

## 4. Onboarding Flows

### Athlete Onboarding Flow

```mermaid
flowchart TD
    A[Discover App] --> B[Download & Install]
    B --> C[Sign Up Email/Phone]
    C --> D[Create Smart Wallet]
    D --> E[Connect Wearable]
    E --> F{Select Data Scopes}
    F -->|Grant Access| G[OAuth Flow]
    F -->|Deny| H[Show Benefits]
    H --> F
    G --> I[Data Sync Test]
    I --> J{Sync Successful?}
    J -->|Yes| K[Onboarding Complete]
    J -->|No| L[Error Handling]
    L --> E
    K --> M[First Workout Prompt]
```

### Gym Admin Onboarding Flow

```mermaid
flowchart TD
    A[Sales Call] --> B[Contract Signing]
    B --> C[Account Creation]
    C --> D[Gym Configuration]
    D --> E[Generate QR Codes]
    E --> F[Team Training]
    F --> G[Member Announcement]
    G --> H[Onboarding Complete]
```

---

## 5. Verification Flows

### Standard Verification Flow

```mermaid
sequenceDiagram
    participant W as Workout Data
    participant AI as AI Service
    participant AX as LulaX
    participant BC as Blockchain

    W->>AI: Submit workout data
    AI->>AI: Extract features
    AI->>AI: Run anomaly detection
    AI->>AI: Calculate verification score
    alt Score >= 0.85
        AI->>AX: Verification passed
        AX->>BC: Mint SBT
        BC->>AX: SBT issued
        AX->>W: Success notification
    else Score < 0.85
        AI->>AX: Flag for review
        AX->>W: Pending status
    end
```

### Manual Review Flow

```mermaid
sequenceDiagram
    participant AI as AI Service
    participant AX as LulaX
    participant G as Gym Admin
    participant BC as Blockchain
    participant A as Athlete

    AI->>AX: Flagged verification
    AX->>G: Notification
    G->>AX: Review details
    G->>AX: Approve or reject
    alt Approved
        AX->>BC: Mint SBT
        BC->>A: Issue credential
        AX->>A: Success notification
    else Rejected
        AX->>A: Rejection notification
        AX->>A: Show reason
    end
```

---

## 6. Dispute Resolution Flows

### Athlete Dispute Flow

```mermaid
sequenceDiagram
    participant A as Athlete
    participant AX as LulaX
    participant G as Gym Admin
    participant S as Support

    A->>AX: View rejected verification
    A->>AX: Submit dispute
    AX->>G: Notify gym admin
    G->>AX: Review dispute
    alt Resolved by Gym
        G->>AX: Approve verification
        AX->>A: Dispute resolved
    else Escalate
        G->>S: Escalate to support
        S->>AX: Review case
        S->>A: Resolution decision
    end
```

---

## Success Metrics by Journey

### Athlete Journey
- **Onboarding Completion**: >80%
- **First Verification Success**: >90%
- **30-Day Retention**: >70%
- **Credential Sharing**: >30%
- **NPS**: >50

### Gym Admin Journey
- **Onboarding Time**: <1 day
- **Member Adoption**: >30% in first month
- **Flag Review Time**: <48 hours
- **Dashboard Usage**: >80% weekly
- **Satisfaction**: >4/5

### Corporate Wellness Journey
- **Integration Time**: <2 weeks
- **Employee Adoption**: >40% in first month
- **Compliance Rate**: >90%
- **Report Generation**: 100% success
- **ROI**: 3:1 to 6:1

---

## 5. Agent Interaction Journey

### Journey Overview
An athlete interacts with LulaX through a Jarvis-like AI agent, using natural language (voice or text) to verify workouts, query credentials, claim rewards, and receive proactive assistance.

### End-to-End Agent Journey

```mermaid
sequenceDiagram
    participant A as Athlete
    participant Agent as AI Agent
    participant AX as LulaX Services
    participant W as Wearable
    participant AI as AI Verification
    participant BC as Blockchain
    participant M as Marketplace

    Note over A: Agent Onboarding
    A->>Agent: "Hey LulaX, verify my workout"
    Agent->>A: "I'll help you verify your workout. First, let me connect to your Apple Watch..."
    Agent->>W: Request workout data
    W->>Agent: Return workout data
    Agent->>A: "Found a 30-minute run. Verifying now..."

    Note over A: Agent Verification Flow
    Agent->>AX: Trigger verification workflow
    AX->>AI: Submit for verification
    AI->>AI: Verify (HR + motion + QR)
    AI->>Agent: Return verification score (0.92)
    Agent->>BC: Mint SBT (via agent)
    BC->>Agent: SBT issued
    Agent->>A: "Your workout is verified! 🎉 Score: 0.92. I've minted your SBT. You're now at 28/30 days for your consistency badge."

    Note over A: Agent Query Flow
    A->>Agent: "What rewards can I get?"
    Agent->>M: Query available rewards
    M->>Agent: Return eligible rewards
    Agent->>BC: Verify user credentials
    BC->>Agent: Return credential data
    Agent->>A: "Based on your credentials, you're eligible for: 1) 20% off at Nike (30-day badge), 2) Free month at Gold's Gym (50 workouts). Would you like me to claim any?"

    Note over A: Proactive Assistance
    Agent->>A: "Good morning! I noticed you usually work out at 7 AM on Tuesdays. It's 7:15 AM—would you like me to check you in at Gold's Gym?"
    A->>Agent: "Yes, please"
    Agent->>AX: Check in at gym
    Agent->>A: "Checked in! Ready for your workout verification."
```

### Detailed Agent Touchpoints

#### 1. Agent Discovery & Setup (Day 1)

**Touchpoints**:
- User discovers agent interface (in-app chat, voice button)
- Agent introduces itself and capabilities
- User grants permissions for agent actions
- Agent connects to wearable devices
- Agent learns user preferences

**Success Criteria**:
- ✅ Agent accessible within app
- ✅ User understands agent capabilities
- ✅ Permissions granted successfully
- ✅ Agent connects to wearables
- ✅ Onboarding completion >80%

**Pain Points Addressed**:
- Complex interfaces → Natural language interaction
- Multiple steps → Single command execution
- Learning curve → Conversational guidance

#### 2. Agent Verification (Day 3)

**Touchpoints**:
- User: "Verify my workout from this morning"
- Agent processes natural language request
- Agent syncs wearable data
- Agent triggers verification workflow
- Agent provides real-time updates
- Agent confirms SBT minting

**Success Criteria**:
- ✅ Agent understands intent correctly (>80% accuracy)
- ✅ Verification completed via agent
- ✅ User receives conversational confirmation
- ✅ Task success rate >90%
- ✅ Response time <3 seconds

**Pain Points Addressed**:
- Manual navigation → Voice/text commands
- Multiple screens → Single conversation
- Unclear status → Real-time agent updates

#### 3. Agent Queries (Ongoing)

**Touchpoints**:
- User asks questions about credentials, rewards, progress
- Agent queries relevant services
- Agent synthesizes information
- Agent provides natural language responses
- Agent suggests next actions

**Success Criteria**:
- ✅ Agent answers questions accurately
- ✅ Information synthesized correctly
- ✅ Suggestions are relevant
- ✅ User satisfaction >4.5/5

**Pain Points Addressed**:
- Information scattered → Unified agent responses
- Complex queries → Natural language understanding
- No guidance → Proactive suggestions

#### 4. Proactive Assistance (Ongoing)

**Touchpoints**:
- Agent notices workout patterns
- Agent suggests check-ins
- Agent reminds about goals
- Agent alerts about rewards
- Agent provides insights

**Success Criteria**:
- ✅ Proactive suggestions are relevant
- ✅ User finds suggestions helpful
- ✅ Opt-in rate >60%
- ✅ User engagement increases

**Pain Points Addressed**:
- Forgetting tasks → Proactive reminders
- Missing opportunities → Agent alerts
- Lack of insights → Agent analytics

### Agent Conversation Examples

#### Example 1: Workout Verification

```
User: "Verify my workout from this morning"

Agent: "I found a 30-minute run from 8:00 AM. 
        Syncing data from your Apple Watch...
        ✓ Heart rate data: Zone 3-4 (moderate-vigorous)
        ✓ Motion data: 5,000 steps, 4.2 km
        ✓ Gym check-in: Gold's Gym confirmed
        Verification score: 0.92
        
        Your workout is verified! 🎉
        I've minted your SBT credential. 
        You're now at 28/30 days for your consistency badge."
```

#### Example 2: Rewards Query

```
User: "What rewards can I get?"

Agent: "Based on your credentials, you're eligible for:
        
        1. 🏃 30-Day Consistency Badge
           → 20% off at Nike (expires in 2 days)
        
        2. 💪 50 Verified Workouts
           → Free month at Gold's Gym
        
        3. 🎯 Current Streak: 25 days
           → Complete 5 more days for premium reward
        
        Would you like me to claim any of these?"
```

#### Example 3: Proactive Assistance

```
Agent: "Good morning! I noticed you usually work out 
        at 7 AM on Tuesdays. It's 7:15 AM—would you 
        like me to check you in at Gold's Gym and 
        prepare for workout verification?"

User: "Yes, please"

Agent: "Done! You're checked in. I'll verify your 
        workout automatically once you're done."
```

### Voice Interaction Scenarios

#### Voice Command Examples
- "Hey LulaX, verify my workout"
- "Show me my fitness achievements this month"
- "What rewards can I unlock?"
- "Check me in at Gold's Gym"
- "Send my 30-day consistency badge to my employer"

#### Voice Response Characteristics
- Natural, conversational tone
- Clear pronunciation
- Appropriate pauses
- Confirmation for critical actions
- Error handling with suggestions

---

*These user journeys will be updated based on user feedback and product iterations.*


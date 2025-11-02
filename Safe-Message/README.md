# Decentralized Encrypted Messaging System Contract

A blockchain-based secure communication platform built on the Stacks blockchain, featuring end-to-end encryption, quantum-resistant cryptography support, contact management, group messaging threads, and comprehensive privacy controls.

## Overview

ChainChat Protocol v4.0.0 is a decentralized encrypted messaging system that enables secure peer-to-peer and group communications on-chain. The protocol emphasizes user privacy, message encryption, and fine-grained access control while maintaining the transparency and immutability benefits of blockchain technology.

## Core Features

### Encrypted Messaging
- End-to-end encrypted message transmission
- Support for quantum-resistant encryption algorithms
- Message priority levels for important communications
- Optional conversation threading for organized discussions
- Maximum message length of 1000 characters

### User Identity Management
- Customizable user profiles with display names
- Public encryption key storage for secure communications
- Privacy level settings (0-10 scale)
- Account status tracking

### Contact Management
- Trusted contact lists with custom nicknames
- Trust level ratings (0-10 scale) for contacts
- Contact categorization for organization
- Easy addition and removal of trusted contacts

### User Blocking System
- Block unwanted users from sending messages
- Specify reasons for blocking
- Complete block list management
- Self-blocking prevention

### Group Conversations
- Create conversation threads with up to 10 participants
- Thread-level privacy controls
- Active/inactive thread status management
- Thread creator controls and permissions
- Thread-specific message filtering

### Administrative Controls
- Platform operational status management
- System maintenance mode
- Emergency shutdown capabilities
- Comprehensive platform statistics and metrics

## Technical Specifications

### Constants and Limits

```clarity
Maximum message content length: 1000 characters
Maximum display name length: 50 characters
Maximum contact nickname length: 50 characters
Maximum encryption key length: 100 characters
Maximum block reason length: 100 characters
Maximum trust level: 10
Maximum privacy level: 10
Maximum group participants: 10
Maximum priority level: 10
Thread identifier offset: 1000
```

### Error Codes

```
ERR-UNAUTHORIZED-ACCESS (200): User lacks permission for operation
ERR-MESSAGE-NOT-FOUND (201): Requested message does not exist
ERR-INVALID-RECIPIENT (202): Invalid recipient or blocked sender
ERR-MESSAGE-TOO-LONG (203): Message exceeds maximum length
ERR-USER-ALREADY-BLOCKED (204): User is already blocked
ERR-USER-NOT-BLOCKED (205): User is not currently blocked
ERR-CANNOT-TARGET-SELF (206): Cannot perform action on self
ERR-INVALID-PAGINATION (207): Invalid pagination parameters
ERR-INVALID-PARAMETERS (208): Invalid function parameters
ERR-INVALID-THREAD (209): Thread does not exist or is invalid
ERR-TRUST-LEVEL-OUT-OF-RANGE (210): Trust level outside valid range
ERR-PRIVACY-LEVEL-OUT-OF-RANGE (211): Privacy level outside valid range
ERR-PLATFORM-DISABLED (212): Platform is not operational
ERR-INSUFFICIENT-PERMISSIONS (213): Insufficient permissions for action
ERR-INVALID-ENCRYPTION-KEY (214): Invalid encryption key format
ERR-TOO-MANY-PARTICIPANTS (215): Too many thread participants
```

## Public Functions

### Messaging Functions

#### send-encrypted-message
Sends an encrypted message to a recipient with optional threading and priority.

**Parameters:**
- `recipient-principal`: The recipient's blockchain address
- `message-content`: The encrypted message content (max 1000 chars)
- `enable-quantum-encryption`: Boolean flag for quantum-resistant encryption
- `thread-reference`: Optional thread ID for group conversations
- `priority-level`: Message priority (0-10)

**Returns:** Message ID on success

**Validations:**
- Sender and recipient must be different
- Recipient must not have blocked sender
- Platform must be operational
- Valid thread reference if provided
- Priority level within valid range

### Profile Management Functions

#### create-user-profile
Creates a new user profile with encryption settings.

**Parameters:**
- `display-name-string`: User's display name (max 50 chars)
- `public-encryption-key`: Optional public key for encryption
- `privacy-level`: Privacy setting (0-10)

**Returns:** Success boolean

#### update-user-profile
Updates an existing user profile.

**Parameters:** Same as create-user-profile

**Returns:** Success boolean

### Contact Management Functions

#### add-trusted-contact
Adds a user to the trusted contact list.

**Parameters:**
- `contact-user-principal`: Contact's blockchain address
- `contact-nickname-string`: Custom nickname (max 50 chars)
- `trust-level`: Trust rating (0-10)

**Returns:** Success boolean

#### remove-trusted-contact
Removes a contact from the trusted list.

**Parameters:**
- `contact-user-principal`: Contact's blockchain address

**Returns:** Success boolean

### Blocking Functions

#### block-user-account
Blocks a user from sending messages.

**Parameters:**
- `target-principal`: User to block
- `blocking-reason`: Reason for blocking (max 100 chars)

**Returns:** Success boolean

#### unblock-user-account
Unblocks a previously blocked user.

**Parameters:**
- `target-principal`: User to unblock

**Returns:** Success boolean

### Thread Management Functions

#### create-conversation-thread
Creates a new group conversation thread.

**Parameters:**
- `participant-list`: List of participant addresses (max 10)
- `privacy-level`: Thread privacy setting (0-10)

**Returns:** Thread ID on success

#### update-conversation-thread-status
Updates the active status of a thread (creator only).

**Parameters:**
- `thread-identifier`: Thread ID
- `active-status`: Boolean active status

**Returns:** Success boolean

### Administrative Functions (Admin Only)

#### set-platform-operational-status
Sets the platform's operational status.

**Parameters:**
- `active-status`: Boolean operational status

**Returns:** New status

#### set-system-maintenance-mode
Toggles system maintenance mode.

**Parameters:**
- `maintenance-enabled`: Boolean maintenance status

**Returns:** New status

#### trigger-emergency-shutdown
Performs an emergency platform shutdown.

**Parameters:**
- `shutdown-reason`: Reason for shutdown (max 200 chars)

**Returns:** Shutdown reason

## Read-Only Functions

### get-message-by-id
Retrieves a specific message by ID.

### get-profile-for-user
Retrieves user profile information.

### check-if-user-blocked
Checks if a user has blocked another user.

### get-contact-information
Retrieves contact details for a relationship.

### get-total-message-count
Returns the total number of messages sent.

### check-platform-operational-status
Verifies platform operational status.

### get-thread-information
Retrieves conversation thread details.

### get-complete-platform-information
Returns comprehensive platform information.

### verify-thread-active-status
Checks if a thread is active.

### get-messages-sent-by-user
Retrieves paginated list of sent messages (authorization required).

### get-messages-received-by-user
Retrieves paginated list of received messages (authorization required).

### get-conversation-thread-messages
Retrieves paginated messages from a thread (authorization required).

### get-administrative-information
Returns administrative platform details.

### get-platform-statistics
Returns comprehensive platform statistics.

## Data Structures

### Message Structure
```clarity
{
    message-sender: principal,
    message-recipient: principal,
    encrypted-content: string-ascii,
    sent-at-block: uint,
    uses-quantum-encryption: bool,
    conversation-thread-id: optional uint,
    message-priority: uint
}
```

### User Profile Structure
```clarity
{
    public-display-name: string-ascii,
    encryption-public-key: optional string-ascii,
    profile-created-at: uint,
    user-privacy-level: uint,
    account-status: string-ascii
}
```

### Block Relationship Structure
```clarity
{
    blocked-at-block: uint,
    blocking-reason: string-ascii
}
```

### Contact Structure
```clarity
{
    contact-nickname: string-ascii,
    contact-added-at: uint,
    contact-trust-level: uint,
    contact-category: string-ascii
}
```

### Thread Structure
```clarity
{
    thread-creator: principal,
    thread-participants: list of principals,
    thread-created-at: uint,
    thread-privacy-level: uint,
    thread-is-active: bool
}
```

## Security Features

### Access Control
- Message authorization validation before sending
- Thread access permission verification
- User blocking enforcement
- Self-targeting prevention
- Admin-only administrative functions

### Privacy Controls
- User-defined privacy levels
- Thread-level privacy settings
- Contact trust ratings
- Optional encryption key management
- Block list privacy

### Platform Safety
- Operational status checks on all transactions
- Maintenance mode support
- Emergency shutdown capability
- Platform administrator controls

## Usage Examples

### Sending a Message
```clarity
(send-encrypted-message 
    recipient-address 
    "encrypted-message-content" 
    true 
    none 
    u5)
```

### Creating a Profile
```clarity
(create-user-profile 
    "DisplayName" 
    (some "public-encryption-key-string") 
    u7)
```

### Blocking a User
```clarity
(block-user-account 
    target-user-address 
    "spam messages")
```

### Creating a Group Thread
```clarity
(create-conversation-thread 
    (list user1 user2 user3) 
    u8)
```

## Platform Statistics

The contract tracks various metrics including:
- Total messages sent
- Platform deployment block
- Current operational status
- Maintenance mode status
- Platform age in blocks
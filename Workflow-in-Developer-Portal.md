## Current Design:

The state of version is managed by using a field called `status` which takes values 0,1,2,3,4
```
  0 - In Progress
  1 - In Review Queue
  2 - In Review
  3 - Rejected
  4 - Live
```
This can become cumbersome and difficult to maintain when more states are introduced.

## Proposed Design:

Workflow gem adds support for creating state machines on any Ruby class.

**Overview:**

A workflow has a state. It can only be in one state at a time. When a workflow changes state, we call that a transition. Additionally, when an event fires, other arbitrary code can be executed, we call those actions. So any given state has a bunch of events, any event in a state causes a transition to another state and potentially causes code to be executed (an action). We can hook into states when they are entered, and exited from, and we can cause transitions to fail (guards), and we can hook in to every transition that occurs ever for whatever reason we can come up with.

Reference: https://github.com/geekq/workflow

**States and Transitions:**

**New States:**


id  | workflow State     | Admin Label              | Developer Label                                
--- | ------------------ | -------------------------|-----------------------
1   | in_development     | In Development           | In Development 
2   | in_review_queue    | Submitted for Approval   | Submitted for Approval
3   | report_generated   | -                        | In Review
4   | content_review     | Content Review Pending   | In Review
5   | code_review        | Code Review Pending      | In Review
6   | qa_testing         | QA Testing Pending       | In Review
7   | security_testing   | Security Testing Pending | In Review
8   | approval_pending   | Approval Pending         | In Review
9   | rejected           | Rejected                 | Rejected
10  | live               | Live                     | Live
11  | deleted            | Marked as Deleted        | Marked as Deleted


**Workflow Diagram:**
![](https://github.com/freshdesk/freshapps-integration/raw/master/images/Freshapps_Workflow.jpg)

```
workflow do
    state :in_development do
      event :submit, :transitions_to => :in_review_queue
    end
    state :in_review_queue do
      event :cancel_submit, :transitions_to => :in_development
      event :generate_report, :transitions_to => :report_generated
    end
    state :report_generated do      
      event :content_review, :transitions_to => :content_review
      event :reject, :transitions_to => :rejected
    end
    state :content_review do
      event :code_review, :transitions_to => :code_review
      event :reject, :transitions_to => :rejected
    end
    state :code_review do
      event :qa_testing, :transitions_to => :qa_testing
      event :reject, :transitions_to => :rejected
    end
    state :qa_testing do
      event :security_testing, :transitions_to => :security_testing
      event :reject, :transitions_to => :rejected
    end
    state :security_testing do
      event :approval_pending, :transitions_to => :approval_pending
      event :reject, :transitions_to => :rejected
    end
    state :approval_pending do
      event :accept, :transitions_to => :live
      event :reject, :transitions_to => :rejected
    end
    state :rejected do
      event :submit, :transitions_to => :in_review_queue
    end
    state :live  do
      event :unpublish, :transitions_to => :deleted
    end
  end
```
## Impact Analysis:

**Schema Changes:**

### 1. versions

Field            | Type                                
-----------------| ------------------
id               | bigint(20)
about            | text
~~status~~       | ~~int(11)~~
workflow_state   | varchar(255)
substate         | int(11)
version_number   | decimal(8,2) 
versionable_id   | bigint(20)
versionable_type | varchar(255)
install_count    | int(11)
instructions     | text
account_id       | bigint(20)


### 2. workflow_transitions (version_states table renamed to workflow_transitions)

Field           | Type                                
--------------- | ------------------
id              | bigint(20)
version_id      | bigint(20)
~~status~~      | ~~int(11)~~
workflow_state  | varchar(255)
~~actor_id~~    | ~~bigint(20)~~
user_id         | bigint(20)
~~feedback_id~~ | ~~bigint(20)~~
account_id      | bigint(20)

### 3. review_comments

Field                  | Type                                
---------------------- | ------------------
id                     | bigint(20)
comments               | text
workflow_transition_id | bigint(20)
account_id             | bigint(20)

### 4. attachments

Field             | type                                
----------------- | ------------------
id                | bigint(20)
attachable_id     | bigint(20)
attachable_type   | varchar(255)
file_file_name    | varchar(255)
file_content_type | varchar(255)
file_file_size    | int(11)
file_updated_at   | datetime
account_id        | bigint(20)

### 5. checklists

Field          | Type                                
-------------- | ------------------
id             | bigint(20)
workflow_state | varchar(255)
description    | text

### 6. checklist_values

Field                  | type                                
---------------------- | ----------
id                     | bigint(20)
workflow_transition_id | bigint(20)
options                | text
user_id                | bigint(20)
account_id             | bigint(20)


### 7. roles

Field | type                                
----- | -----------
id    | bigint(20)
name  | varchar(255)

### 8. user_roles

Field   | type                                
------- | ----------
user_id | bigint(20)
role_id | bigint(20)


### 9. users

Field         | Type                                
------------- | --------
...           | ...
~~user_type~~ | ~~int~~


### Role Management

Refer: https://github.com/freshdesk/freshapps-integration/wiki/Authentication-and-Authorization

### Report Generation

- When a plug/theme is submitted, automatically code scanning tool like jslint will be run using delayed job and the report is stored in s3

### Email Notification

- During transition from one state to another, user can add review comments/notes with attachments(reports, logs, screenshots)
- Review comments will be notified to next actionable team alias

### Checklist

- Master table to maintain checklist against each workflow state
- User can save, retrieve and submit the checklist

### Awaiting developer's response

- At any state, if the reviewer/analyst requires developer's input, he will request for clarification. We will mark 'substate' as 'Awaiting developer's response'
- Once the developer responds, we will mark 'substate' as 'developer responded'

### Review History

- Reviewer/Analyst/Super Admin can view comments/attachments captured during all state transitions
- Developer can view only the comments/attachments composed by support person

### Mark Version as Deleted

- Clear live plugs/themes memcache keys
- If the plug/theme has another live version, that will be displayed in marketplace listing
- Adding a new version will be allowed and it will be a clone of previous live version (TBD)
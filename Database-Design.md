```mermaid
erDiagram
    USERS {
        id string PK
        email string
        name string
        role string
        avatar string
        auth_provider string
        provider_id string
        created datetime
        updated datetime
    }
    
    MEMBERS {
        id string PK
        name string
        birthdate date
        grade string
        mobile string
        whatsapp string
        snapchat string
        tiktok string
        instagram string
        notes text
        is_active boolean
        created datetime
        updated datetime
    }
    
    GROUPS {
        id string PK
        name string
        description text
        age_range string
        leader_id string FK
        created datetime
        updated datetime
    }
    
    FAMILY_RELATIONSHIPS {
        id string PK
        member_id string FK
        related_member_id string FK
        relationship_type string
    }
    
    GROUP_MEMBERS {
        id string PK
        group_id string FK
        member_id string FK
        joined_date date
    }
    
    ATTENDANCE_RECORDS {
        id string PK
        group_id string FK
        session_date date
        created_by string FK
        created datetime
    }
    
    ATTENDANCE_ENTRIES {
        id string PK
        attendance_record_id string FK
        member_id string FK
        status string
        arrival_time datetime
        notes text
    }
    
    ABSENCE_FOLLOWUPS {
        id string PK
        attendance_entry_id string FK
        assigned_leader_id string FK
        status string
        reason string
        contact_method string
        contact_timestamp datetime
        notes text
        created datetime
        updated datetime
    }
    
    EVENTS {
        id string PK
        title string
        description text
        start_datetime datetime
        end_datetime datetime
        event_type string
        created_by string FK
        created datetime
        updated datetime
    }
    
    EVENT_LEADERS {
        id string PK
        event_id string FK
        leader_id string FK
        role string
    }

    USERS ||--o{ GROUPS : "leads"
    USERS ||--o{ ATTENDANCE_RECORDS : "creates"
    USERS ||--o{ ABSENCE_FOLLOWUPS : "assigned_to"
    USERS ||--o{ EVENTS : "creates"
    USERS ||--o{ EVENT_LEADERS : "participates"
    
    MEMBERS ||--o{ GROUP_MEMBERS : "belongs_to"
    MEMBERS ||--o{ ATTENDANCE_ENTRIES : "has"
    MEMBERS ||--o{ FAMILY_RELATIONSHIPS : "has"
    MEMBERS ||--o{ FAMILY_RELATIONSHIPS : "related_to"
    
    GROUPS ||--o{ GROUP_MEMBERS : "contains"
    GROUPS ||--o{ ATTENDANCE_RECORDS : "has"
    
    ATTENDANCE_RECORDS ||--o{ ATTENDANCE_ENTRIES : "contains"
    ATTENDANCE_ENTRIES ||--o{ ABSENCE_FOLLOWUPS : "generates"
    
    EVENTS ||--o{ EVENT_LEADERS : "has"
```
Practical n8n workflow examples for common Confluence Cloud scenarios. All examples are ready to use!

## 📋 Content Management

### 1. Automated Weekly Reports

**Scenario**: Automatically create a new report page every Monday

```json
{
  "meta": {
    "instanceId": "workflow-weekly-reports"
  },
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "cronExpression",
              "expression": "0 9 * * 1"
            }
          ]
        }
      },
      "name": "Every Monday 9:00",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "TEAM",
        "title": "Weekly Report CW {{ $now.format('WW/YYYY') }}",
        "body": {
          "representation": "storage",
          "value": "<h2>Weekly Report CW {{ $now.format('WW/YYYY') }}</h2>\n<p>Created on: {{ $now.format('DD.MM.YYYY HH:mm') }}</p>\n\n<h3>🎯 Goals This Week</h3>\n<ul>\n<li>Goal 1</li>\n<li>Goal 2</li>\n</ul>\n\n<h3>✅ Completed</h3>\n<ul>\n<li>Task 1</li>\n</ul>\n\n<h3>🔄 In Progress</h3>\n<ul>\n<li>Task 2</li>\n</ul>"
        }
      },
      "name": "Create Report Page",
      "type": "confluence-cloud",
      "position": [460, 300]
    }
  ],
  "connections": {
    "Every Monday 9:00": {
      "main": [
        [
          {
            "node": "Create Report Page",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### 2. Meeting Notes from Calendar Events

**Scenario**: Automatically create Confluence pages for calendar events

```json
{
  "meta": {
    "instanceId": "workflow-meeting-notes"
  },
  "nodes": [
    {
      "parameters": {
        "calendar": "primary",
        "options": {}
      },
      "name": "Google Calendar",
      "type": "n8n-nodes-base.googleCalendarTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{ $json.summary }}",
              "operation": "contains",
              "value2": "Meeting"
            }
          ]
        }
      },
      "name": "Only Meetings",
      "type": "n8n-nodes-base.if",
      "position": [460, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "MEETINGS",
        "title": "{{ $json.summary }} - {{ $json.start.dateTime.slice(0,10) }}",
        "body": {
          "representation": "storage",
          "value": "<h2>{{ $json.summary }}</h2>\n<p><strong>Date:</strong> {{ $json.start.dateTime.slice(0,10) }}</p>\n<p><strong>Time:</strong> {{ $json.start.dateTime.slice(11,16) }} - {{ $json.end.dateTime.slice(11,16) }}</p>\n\n<h3>📋 Agenda</h3>\n<ul>\n<li>Item 1</li>\n<li>Item 2</li>\n</ul>\n\n<h3>✅ Decisions</h3>\n<ul>\n<li>Decision 1</li>\n</ul>\n\n<h3>🎯 Action Items</h3>\n<ul>\n<li>Action Item 1</li>\n</ul>"
        }
      },
      "name": "Create Meeting Page",
      "type": "confluence-cloud",
      "position": [680, 240]
    }
  ]
}
```

## 🔄 Integration Workflows

### 3. Jira Issues to Confluence Documentation

**Scenario**: Automatically create documentation pages for new Jira bugs

```json
{
  "nodes": [
    {
      "parameters": {
        "project": "BUG",
        "event": "created"
      },
      "name": "Jira Trigger",
      "type": "n8n-nodes-base.jiraTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "DOCS",
        "title": "Bug Documentation: {{ $json.fields.summary }}",
        "body": {
          "representation": "storage",
          "value": "<h2>Bug: {{ $json.fields.summary }}</h2>\n<p><strong>Jira Ticket:</strong> <a href=\"{{ $json.self }}\">{{ $json.key }}</a></p>\n<p><strong>Priority:</strong> {{ $json.fields.priority.name }}</p>\n<p><strong>Reporter:</strong> {{ $json.fields.reporter.displayName }}</p>\n\n<h3>📝 Description</h3>\n<p>{{ $json.fields.description }}</p>\n\n<h3>🔍 Reproduction Steps</h3>\n<ol>\n<li>Step 1</li>\n<li>Step 2</li>\n</ol>\n\n<h3>🛠 Solution</h3>\n<p>To be added...</p>"
        }
      },
      "name": "Bug Documentation",
      "type": "confluence-cloud",
      "position": [460, 300]
    }
  ]
}
```

### 4. Slack Messages to Confluence Archive

**Scenario**: Archive important Slack discussions to Confluence

```json
{
  "nodes": [
    {
      "parameters": {
        "channel": "important-discussions",
        "options": {
          "includeBot": false
        }
      },
      "name": "Slack Trigger",
      "type": "n8n-nodes-base.slackTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{ $json.text }}",
              "operation": "contains",
              "value2": "📚 Archive"
            }
          ]
        }
      },
      "name": "Has Archive Tag?",
      "type": "n8n-nodes-base.if",
      "position": [460, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "ARCHIVE",
        "title": "Slack Discussion - {{ $now.format('DD.MM.YYYY') }}",
        "body": {
          "representation": "storage",
          "value": "<h2>Slack Discussion</h2>\n<p><strong>Channel:</strong> #{{ $json.channel }}</p>\n<p><strong>Date:</strong> {{ $now.format('DD.MM.YYYY HH:mm') }}</p>\n<p><strong>From:</strong> {{ $json.user_name }}</p>\n\n<h3>💬 Message</h3>\n<blockquote>\n<p>{{ $json.text }}</p>\n</blockquote>"
        }
      },
      "name": "Archive Discussion",
      "type": "confluence-cloud",
      "position": [680, 240]
    }
  ]
}
```

## 📊 Monitoring & Reports

### 5. Space Analytics Collection

**Scenario**: Weekly reports on space activities

```json
{
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "cronExpression", 
              "expression": "0 8 * * 1"
            }
          ]
        }
      },
      "name": "Weekly Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "space",
        "operation": "getSpaces",
        "returnAll": true
      },
      "name": "Get All Spaces",
      "type": "confluence-cloud",
      "position": [460, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "getPages",
        "spaceKey": "={{ $json.key }}",
        "additionalFields": {
          "createdSince": "={{ $now.minus({ days: 7 }).toISO() }}"
        }
      },
      "name": "New Pages (7 days)",
      "type": "confluence-cloud",
      "position": [680, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "REPORTS",
        "title": "Space Analytics CW {{ $now.format('WW/YYYY') }}",
        "body": {
          "representation": "storage",
          "value": "<h2>📊 Space Activity CW {{ $now.format('WW/YYYY') }}</h2>\n<p><strong>Period:</strong> {{ $now.minus({ days: 7 }).format('DD.MM.YYYY') }} - {{ $now.format('DD.MM.YYYY') }}</p>\n\n<h3>📈 Summary</h3>\n<ul>\n<li><strong>Active Spaces:</strong> {{ $('Get All Spaces').all().length }}</li>\n<li><strong>New Pages:</strong> {{ $('New Pages (7 days)').all().length }}</li>\n</ul>"
        }
      },
      "name": "Analytics Report",
      "type": "confluence-cloud",
      "position": [900, 300]
    }
  ]
}
```

## 🎯 Content Migration

### 6. CSV Data to Confluence Pages

**Scenario**: Import table data as structured Confluence pages

```json
{
  "nodes": [
    {
      "parameters": {
        "filePath": "/data/products.csv",
        "options": {
          "delimiter": ";"
        }
      },
      "name": "Load CSV",
      "type": "n8n-nodes-base.readFile",
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "PRODUCTS",
        "title": "Product: {{ $json.name }}",
        "body": {
          "representation": "storage",
          "value": "<h2>{{ $json.name }}</h2>\n<p><strong>ID:</strong> {{ $json.id }}</p>\n<p><strong>Category:</strong> {{ $json.category }}</p>\n<p><strong>Price:</strong> ${{ $json.price }}</p>\n\n<h3>📝 Description</h3>\n<p>{{ $json.description }}</p>\n\n<h3>🏷️ Details</h3>\n<ul>\n<li><strong>Available since:</strong> {{ $json.available_since }}</li>\n<li><strong>Status:</strong> {{ $json.status }}</li>\n</ul>"
        }
      },
      "name": "Create Product Page",
      "type": "confluence-cloud",
      "position": [460, 300]
    }
  ]
}
```

### 7. Knowledge Base Sync

**Scenario**: Sync external documentation to Confluence

```json
{
  "nodes": [
    {
      "parameters": {
        "url": "https://api.external-docs.com/articles",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "httpBasicAuth"
      },
      "name": "Fetch External Docs",
      "type": "n8n-nodes-base.httpRequest",
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "page",
        "operation": "createPage",
        "spaceKey": "KB",
        "title": "{{ $json.title }}",
        "body": {
          "representation": "storage",
          "value": "<h2>{{ $json.title }}</h2>\n<p><strong>Last Updated:</strong> {{ $json.updated_at }}</p>\n<p><strong>Author:</strong> {{ $json.author }}</p>\n\n<h3>📖 Content</h3>\n{{ $json.content }}\n\n<p><em>Synced from external system on {{ $now.format('DD.MM.YYYY HH:mm') }}</em></p>"
        }
      },
      "name": "Sync to Confluence",
      "type": "confluence-cloud",
      "position": [460, 300]
    }
  ]
}
```

## 🚀 Best Practices for Custom Workflows

### Error Handling
```json
{
  "parameters": {
    "options": {
      "continueOnFail": true
    }
  }
}
```

### Rate Limiting
```json
{
  "parameters": {
    "amount": 2,
    "unit": "seconds"
  },
  "name": "Wait",
  "type": "n8n-nodes-base.wait"
}
```

### Dynamic Content
```javascript
// Dynamic titles with dates
"title": "Report {{ $now.format('YYYY-MM-DD') }}"

// Conditional content
"{{ $json.priority === 'high' ? '🚨 HIGH: ' : '' }}{{ $json.title }}"

// HTML content with variables
"value": "<p><strong>Status:</strong> {{ $json.status }}</p>"
```

### Content Templates
```html
<!-- Standard page template -->
<h2>{{ $json.title }}</h2>
<p><strong>Created:</strong> {{ $now.format('DD.MM.YYYY') }}</p>
<p><strong>Author:</strong> {{ $json.author }}</p>

<h3>📋 Overview</h3>
<p>{{ $json.description }}</p>

<h3>🔗 Related Links</h3>
<ul>
<li><a href="{{ $json.link }}">Source</a></li>
</ul>
```

## 💡 Advanced Use Cases

### Multi-Space Content Syndication
Automatically publish content to multiple spaces based on tags or categories.

### Automated Documentation Updates
Keep technical documentation in sync with code changes via Git webhooks.

### Content Approval Workflows
Implement review processes with status tracking and notification systems.

### Internationalization
Create multi-language versions of content with automatic translation services.

### Backup and Versioning
Regular backup of critical content with version control and restore capabilities.

## 🔧 Troubleshooting Tips

### Common Issues
- **Rate Limits**: Add wait nodes between batch operations
- **Large Content**: Split large operations into smaller chunks
- **Authentication**: Verify credentials and permissions regularly
- **API Limits**: Monitor usage and implement backoff strategies

### Performance Optimization
- Use specific filters to reduce data transfer
- Implement pagination for large datasets
- Cache frequently accessed content
- Monitor workflow execution times

---

**💬 Have your own workflow ideas?** Share them in the [GitHub Discussions](https://github.com/[your-username]/n8n-nodes-confluence-cloud/discussions)!

**🐛 Found an issue?** Report it in [GitHub Issues](https://github.com/[your-username]/n8n-nodes-confluence-cloud/issues)!
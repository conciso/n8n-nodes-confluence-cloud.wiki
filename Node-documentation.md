Complete reference for all available operations in the Confluence Cloud Node.

## 📋 Supported Operations

### 📁 Space Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Spaces** | Retrieve all spaces or search for specific ones | V2 |
| **Get Space** | Get details of a specific space | V2 |
| **Create Space** | Create a new space | V2 |
| **Update Space** | Modify space properties | V2 |
| **Delete Space** | Remove a space | V2 |

### 📄 Page Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Pages** | List pages with filtering options | V2 |
| **Get Page** | Retrieve a specific page | V2 |
| **Create Page** | Create new page content | V2 |
| **Update Page** | Modify existing pages | V2 |
| **Delete Page** | Remove pages | V2 |

### 💬 Comment Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Comments** | Retrieve comments for content | V2 |
| **Add Comment** | Create new comments | V2 |
| **Update Comment** | Modify existing comments | V2 |
| **Delete Comment** | Remove comments | V2 |

### 🏷️ Label Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Labels** | Retrieve labels for content | V2 |
| **Add Labels** | Attach labels to content | V2 |
| **Remove Labels** | Remove labels from content | V2 |

### 🔍 Search Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Search Content** | Search across all content types | V2 |
| **Get Content** | Retrieve content by ID | V2 |

### 👥 User Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Users** | List users in the instance | V2 |
| **Get User** | Get specific user details | V2 |

### 📊 Analytics Operations
| Operation | Description | API Version |
|-----------|-------------|-------------|
| **Get Analytics** | Retrieve content analytics | V2 |
| **Get Views** | Get page view statistics | V2 |

## 🔧 API Compatibility

This node supports both Confluence API versions:

- **V2 API** (preferred) - Modern, optimized endpoints
- **V1 API** (legacy) - Fallback for older functionality

The node automatically selects the best available API version for each operation.

## 💡 Usage Guidelines

### Pagination
For large datasets, use pagination parameters:
- `limit`: Number of results per request (max 250)
- `cursor`: For navigating through large result sets
- `returnAll`: Automatically fetch all results

### Content Formats
- **Storage Format**: For programmatic content creation
- **Atlas Document Format**: For modern Confluence editors
- **Wiki Markup**: Legacy format (limited support)

### Error Handling
The node automatically handles:
- Rate limiting with exponential backoff
- Temporary connection errors
- API version fallbacks
- Authentication renewal

### Performance Tips
- Use specific filters to reduce data transfer
- Implement batch operations for bulk changes
- Cache frequently accessed data
- Monitor API rate limits in workflow logs

## 🚫 Unsupported Operations?

If you need Confluence API endpoints not covered by this node:

1. Use the [HTTP Request Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
2. Use your Confluence Cloud API credentials
3. Reference: [Confluence Cloud REST API Docs](https://developer.atlassian.com/cloud/confluence/rest/v2/)

## 📚 Additional Resources

- [Workflow Examples](./Workflow-Examples) - Practical usage examples
- [Credentials Setup](./Credentials-Setup) - Authentication setup
- [Confluence API Documentation](https://developer.atlassian.com/cloud/confluence/rest/v2/)
- [Confluence Storage Format](https://confluence.atlassian.com/doc/confluence-storage-format-790796544.html)

## 🔄 Migration from Other Nodes

### From Basic HTTP Request
Replace manual API calls with structured node operations for better maintainability and error handling.

### From Legacy Confluence Nodes
This node provides more comprehensive coverage and better performance than older implementations.
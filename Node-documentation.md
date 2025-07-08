Complete reference for all available operations in the Confluence Cloud Node.

## 📋 Supported Operations

### 📁 Space Operations
| Operation | Method | Path | API Version |
|-----------|--------|------|-------------|
| **Get Spaces** | GET | `/spaces` | V2 |
| **Get Space** | GET | `/spaces/{id}` | V2 |
| **Create Space** | POST | `/space` | V1 (Legacy) |
| **Update Space** | PUT | `/space/{spaceKey}` | V1 (Legacy) |
| **Delete Space** | DELETE | `/space/{spaceKey}` | V1 (Legacy) |

### 📄 Page Operations
| Operation | Method | Path | API Version |
|-----------|--------|------|-------------|
| **Get Pages** | GET | `/pages` | V2 |
| **Create Page** | POST | `/pages` | V2 |
| **Get Page** | GET | `/pages/{id}` | V2 |
| **Update Page** | PUT | `/pages/{id}` | V2 |
| **Delete Page** | DELETE | `/pages/{id}` | V2 |
| **Get Space Pages** | GET | `/spaces/{id}/pages` | V2 |

### 🏗️ Template Operations
| Operation | Method | Path | API Version |
|-----------|--------|------|-------------|
| **Get Page Templates** | GET | `/template/page` | V1 (Legacy) |
| **Get Blueprint Templates** | GET | `/template/blueprint` | V1 (Legacy) |
| **Create Template** | POST | `/template` | V1 (Legacy) |
| **Update Template** | PUT | `/template` | V1 (Legacy) |
| **Get Template** | GET | `/template/{contentTemplateId}` | V1 (Legacy) |
| **Delete Template** | DELETE | `/template/{contentTemplateId}` | V1 (Legacy) |

### 🔍 Search Operations
| Operation | Method | Path | API Version |
|-----------|--------|------|-------------|
| **Search Content** | GET | `/content/search` | V1 (Legacy) |

### 💬 Comment Operations
| Operation | Method | Path | API Version |
|-----------|--------|------|-------------|
| **Get Page Footer Comments** | GET | `/pages/{id}/footer-comments` | V2 |
| **Get Page Inline Comments** | GET | `/pages/{id}/inline-comments` | V2 |
| **Get Blog Footer Comments** | GET | `/blogposts/{id}/footer-comments` | V2 |
| **Get Blog Inline Comments** | GET | `/blogposts/{id}/inline-comments` | V2 |
| **Get Custom Content Comments** | GET | `/custom-content/{id}/footer-comments` | V2 |
| **Get Footer Comments** | GET | `/footer-comments` | V2 |
| **Create Footer Comment** | POST | `/footer-comments` | V2 |
| **Get Footer Comment** | GET | `/footer-comments/{comment-id}` | V2 |
| **Update Footer Comment** | PUT | `/footer-comments/{comment-id}` | V2 |
| **Delete Footer Comment** | DELETE | `/footer-comments/{comment-id}` | V2 |
| **Get Footer Comment Children** | GET | `/footer-comments/{id}/children` | V2 |
| **Get Inline Comments** | GET | `/inline-comments` | V2 |
| **Create Inline Comment** | POST | `/inline-comments` | V2 |
| **Get Inline Comment** | GET | `/inline-comments/{comment-id}` | V2 |
| **Update Inline Comment** | PUT | `/inline-comments/{comment-id}` | V2 |
| **Delete Inline Comment** | DELETE | `/inline-comments/{comment-id}` | V2 |
| **Get Inline Comment Children** | GET | `/inline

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
# artifical-intelligence-project
*Project Name: n8n Phishing Email Detector*  
{
  "name": "email",
  "nodes": [
    {
      "parameters": {
        "options": {}
      },
      "type": "n8n-nodes-base.emailReadImap",
      "typeVersion": 2.1,
      "position": [
        -336,
        320
      ],
      "id": "4047d037-fd0d-4cbc-89d1-c877100879df",
      "name": "Email Trigger (IMAP)",
      "credentials": {
        "imap": {
          "id": "442AUc4G0aUugHlJ",
          "name": "IMAP account 2"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// Simple phishing check for beginners\nconst email = $json.from || \"\";\nconst subject = $json.subject || \"\";\nconst body = ($json.textPlain || \"\") + \" \" + ($json.textHtml || \"\");\n\nlet score = 0;\nlet reasons = [];\n\n// 1. Check if the email asks to click a link or verify account\nif (body.includes(\"click here\") || body.includes(\"verify\") || body.includes(\"update account\")) {\n  score += 30;\n  reasons.push(\"Suspicious link or verification request\");\n}\n\n// 2. Check for urgent or scary words\nif (subject.toLowerCase().includes(\"urgent\") || subject.toLowerCase().includes(\"password\") || subject.toLowerCase().includes(\"bank\")) {\n  score += 20;\n  reasons.push(\"Urgent or bank-related subject\");\n}\n\n// 3. Check if email sender looks weird\nif (email.includes(\"noreply\") === false && email.includes(\"@gmail.com\") === false && email.includes(\"@yahoo.com\") === false) {\n  score += 20;\n  reasons.push(\"Unusual sender domain\");\n}\n\n// 4. Bonus: all caps or too many exclamation marks\nif (subject === subject.toUpperCase() || subject.includes(\"!!!\")) {\n  score += 10;\n  reasons.push(\"Aggressive subject formatting\");\n}\n\n// Final decision\nlet message = \"✅ Email looks normal\";\nif (score >= 40) {\n  message = \"⚠️ Phishing suspected!\";\n}\n\nreturn [{\n  json: {\n    from: email,\n    subject,\n    score,\n    reasons,\n    result: message\n  }\n}];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -112,
        320
      ],
      "id": "a0a0b2fa-68a2-40cd-a763-b2d804d45c8e",
      "name": "Code in JavaScript"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "2cceed3e-6977-49e8-a79d-0afd308701f8",
              "leftValue": "={{$json[\"score\"]}}",
              "rightValue": 0,
              "operator": {
                "type": "number",
                "operation": "gte"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [
        112,
        320
      ],
      "id": "3d6a430c-f2d0-42b6-b0d5-ce4fdf64d1d0",
      "name": "If"
    },
    {
      "parameters": {
        "sendTo": "areejabbasiasa@gmail.com",
        "subject": "⚠️ Phishing Alert: Suspicious Email Detected",
        "emailType": "text",
        "message": "=A potentially suspicious email has been detected:\n\n**From:** {{ $json.from }}\n**Subject:** {{ $json.subject }}\n**Phishing Score:** {{ $json.score }}/100\n\n**Reasons for suspicion:**\n{{ $json.reasons.join(\"\\n- \") }}\n\n**Result:** {{ $json.result }}\n\nPlease review this email carefully and do not click any links or provide personal information.",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        336,
        320
      ],
      "id": "9928f5ac-7806-4e4e-bb6a-b2c310a88fb6",
      "name": "Send a message",
      "webhookId": "9253467c-1edb-4f2e-bec2-a46efc968f72",
      "credentials": {
        "gmailOAuth2": {
          "id": "zwuN5ROlWrvBSQsV",
          "name": "Gmail account"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Email Trigger (IMAP)": {
      "main": [
        [
          {
            "node": "Code in JavaScript",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code in JavaScript": {
      "main": [
        [
          {
            "node": "If",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "If": {
      "main": [
        [
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "43da1d0c-1780-4c94-8c0d-c99ce62a342c",
  "meta": {
    "instanceId": "ce43201bf04f60aec435b2a9ddb23646fe5e5b73f4ca52865b2d8ef19106f806"
  },
  "id": "zhJTpsQOUSkWFB8N",
  "tags": []
}

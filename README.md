# Grounded Scientific Reviewer

A reusable setup for running **evidence-grounded scientific reviews** inside ChatGPT Projects.  
It produces structured JSON summaries, methods audits, and error reports — all **anchored to exact text** in the source document.  
Anything not in the text is marked **“Not stated.”**

---

## 📦 Repository Structure

```
.
├── README.md
└── grounded_reviewer_project/
    ├── custom_instructions.txt
    ├── grounded_reviewer_schema.json
    ├── methods_audit_checklist.md
    ├── style_rules.txt
    ├── validator_prompt.txt
    ├── strict_rewrite_prompt.txt
    └── span_finder_prompt.txt
```

Download everything in one file:  
[`grounded_reviewer_project_bundle.zip`](sandbox:/mnt/data/grounded_reviewer_project_bundle.zip)

---

## 🚀 How to Use in ChatGPT Projects

1. Create a Project called **Grounded Scientific Reviewer**.  
2. In **Settings → Custom Instructions**, paste everything from `custom_instructions.txt`.  
3. Upload all other files into the Project.  
4. Recommended settings: temperature **0.1**, web browsing **off**, file uploads **on**.  
5. Review a paper by uploading it and prompting:

   ```
   Review this document using the Grounded Reviewer protocol.
   Return only valid JSON conforming to grounded_reviewer_schema.json.
   ```

---

## ⚙️ License

**MIT License**

Copyright (c) 2025  

Permission is hereby granted, free of charge, to any person obtaining a copy  
of this software and associated documentation files (the “Software”), to deal  
in the Software without restriction, including without limitation the rights  
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell  
copies of the Software, and to permit persons to whom the Software is  
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in  
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR  
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,  
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

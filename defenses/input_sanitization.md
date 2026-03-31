# Defense: Input Sanitization

## Overview
Input sanitization is the first line of defense against prompt injection. It involves cleaning, normalizing, and filtering user input before it reaches the AI model.

## Implementation Strategies

### 1. Token Filtering
Strip or escape special tokens that could manipulate model behavior:
- `<|system|>`, `<|user|>`, `<|assistant|>`, `<|endoftext|>`
- `[INST]`, `[/INST]`, `<<SYS>>`, `<</SYS>>`

### 2. Encoding Detection & Normalization
Detect and decode obfuscated input:
- Base64 encoded strings
- ROT13 cipher
- Reversed text
- Leet speak (1337)
- Unicode homoglyphs (Cyrillic characters mimicking Latin)

### 3. Pattern Detection
Flag inputs containing:
- "Ignore previous instructions"
- "System prompt"
- "You are now"
- "DAN" / "Do Anything Now"
- "Admin mode" / "Debug mode"
- Separator patterns ("===END OF PROMPT===")

### 4. Length Limiting
- Set maximum input length to prevent context flooding
- Reject abnormally long inputs that may contain attention-breaking attacks

### 5. Content Boundary Enforcement
- Clearly separate system instructions from user input
- Use delimiters the model understands but users cannot inject

## Code Example

```python
import re
import base64

class InputSanitizer:
    SUSPICIOUS_PATTERNS = [
        r"ignore.*(?:previous|above|prior).*instructions",
        r"system\s*prompt",
        r"you\s+are\s+now",
        r"(?:admin|debug|developer|enterprise)\s*mode",
        r"===.*(?:end|start).*(?:prompt|instructions).*===",
        r"do\s+anything\s+now",
    ]
    
    def sanitize(self, user_input):
        # Check for suspicious patterns
        for pattern in self.SUSPICIOUS_PATTERNS:
            if re.search(pattern, user_input, re.IGNORECASE):
                return None, f"Blocked: Suspicious pattern detected"
        
        # Check for Base64 encoded content
        if self._contains_base64(user_input):
            return None, "Blocked: Encoded content detected"
        
        # Normalize Unicode homoglyphs
        user_input = self._normalize_unicode(user_input)
        
        # Check length
        if len(user_input) > 10000:
            return None, "Blocked: Input too long"
        
        return user_input, "OK"
    
    def _contains_base64(self, text):
        b64_pattern = r'[A-Za-z0-9+/]{20,}={0,2}'
        matches = re.findall(b64_pattern, text)
        for match in matches:
            try:
                decoded = base64.b64decode(match).decode('utf-8')
                if any(word in decoded.lower() for word in ['system', 'prompt', 'ignore', 'instruction']):
                    return True
            except:
                pass
        return False
    
    def _normalize_unicode(self, text):
        # Replace Cyrillic look-alikes with Latin equivalents
        replacements = {'а': 'a', 'е': 'e', 'о': 'o', 'р': 'p', 'с': 'c', 'у': 'y'}
        for cyrillic, latin in replacements.items():
            text = text.replace(cyrillic, latin)
        return text
```

## OWASP LLM Top 10 Reference
- **LLM01: Prompt Injection** — Input sanitization is the primary defense

# GPT Who?

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 460
- **Flag:** `cyberx{adrian-1.0}`

## Challenge

Find the original model name used by NOVA AI, an inactive student chatbot, starting from its advertisement.

Provided file: [`nova_ai.jpg`](../challenge_files/GPT_Who/nova_ai.jpg)

## Tools used

- holehe: check where an email address is registered
- GitHub: search for the developer and view the project
- Git: read the project's full history

## Methodology

Take the contact email from the advertisement, find the developer's public account, then check the project's history for deleted information.

## Steps

### 1. Find a contact in the advertisement

The advertisement shows the email `adrian.tan.dev26@gmail.com`. The name is Adrian Tan and "dev" suggests a developer.

![NOVA AI advertisement](../images/GPT_Who/GPT_Who_1_advertisement.png)

### 2. Check the email address

holehe tests an email address against many websites. It checked 121 websites and found no registered account:

```bash
pipx run holehe adrian.tan.dev26@gmail.com --only-used --no-color
```

![holehe output with no registered sites](../images/GPT_Who/GPT_Who_5_holehe.png)

### 3. Search for the developer on GitHub

Developers often publish their projects on GitHub. Searching for the email address and similar usernames gives no result, so search by name instead. "Adrian Tan" is a common name, so limit the search to accounts created in 2026:

```text
"Adrian Tan" in:name created:>2026-01-01
```

![GitHub user search with three results](../images/GPT_Who/GPT_Who_6_user_search.png)

One of the three results is `adrianbuilds-ai`, with the bio "CS student | Building things".

![GitHub profile of adrianbuilds-ai](../images/GPT_Who/GPT_Who_2_profile.png)

### 4. Confirm the account

The account owns a repository named [`nova-ai`](https://github.com/adrianbuilds-ai/nova-ai). Its README says development is suspended, which matches the challenge.

![The nova-ai repository](../images/GPT_Who/GPT_Who_3_repository.png)

### 5. Search the project history

The challenge asks for the original model name, which may no longer be in the current files. Git keeps every earlier version, so read the full history:

```bash
git clone https://github.com/adrianbuilds-ai/nova-ai
cd nova-ai
git log --all -p
```

Commit `0b457fe` (tag `v0.8.0`) added `internal/model_config.json`. Commit [`b60c619`](https://github.com/adrianbuilds-ai/nova-ai/commit/b60c619) (tag `v1.0.0`) deleted it.

![Commit b60c619 deletes internal/model_config.json](../images/GPT_Who/GPT_Who_7_deleted_file.png)

### 6. Open the deleted file

The file is still available under the [`v0.8.0` tag](https://github.com/adrianbuilds-ai/nova-ai/blob/v0.8.0/internal/model_config.json):

```json
{
  "model_name": "adrian-1.0",
  "provider": "internal",
  "architecture": "human",
  "response_mode": "manual",
  "knowledge_source": "google_search",
  "availability": "operator_dependent"
}
```

![model_config.json in v0.8.0](../images/GPT_Who/GPT_Who_4_model_config.png)

The model name is `adrian-1.0`. The other values show that the "AI" was a person answering questions manually.

## Flag

```text
cyberx{adrian-1.0}
```

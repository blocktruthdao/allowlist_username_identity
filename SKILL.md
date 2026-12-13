# Allowlist Username Identity

## Treat a username as a profile

- Treat each username as one durable profile that can own wallets on more than one chain.

- Read the saved username mapping before you prepare a batch and use only names from that mapping.

- Never invent a username and never create a numbered variant of a saved name.

- Check the service rename limit before you submit because a wrong name can stay locked for days.

## Ask before you submit

- Ask the user which saved usernames to use when the task gives no username set.

- Ask again when the saved sets do not cover the number of wallets in the batch.

- Wait for the answer before the first submission even when the user said to work all the entries.

- Record the chosen username, wallet address and chain together before you submit.

## Use each wallet's own contact identity

- Use the username assigned to a wallet for every contact and name field in that wallet's entry.

- Use the user's main handle only for the main wallet and never reuse it for other wallets.

- Do not submit a wallet twice and check its submission status before you retry it.

- Pace a batch when the service rate limits submissions and stop at the first rate limit response.

## Verify before you report success

- Verify each submission through the service status check or confirmation response.

- Report the username, wallet and verification result for every entry you submit.

- Report a blocked or failed entry with the cause instead of moving it silently to another username.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Submit a small pilot batch and verify every entry before you submit the rest.

- Ask the user to confirm a fresh username set when the saved sets are exhausted.

- Keep the username to wallet mapping updated after every verified submission so the next batch starts from the same record.

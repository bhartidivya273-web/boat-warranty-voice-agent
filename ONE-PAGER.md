# boAt warranty replacement voice agent

**Call the agent:** https://bolna.ai/a/36261dc7-1fbf-45cd-ac06-4551446564e7

**What it does.** Answers a boAt support call, checks who is calling, checks the warranty, and books a free replacement pickup. If it cannot, it raises a ticket and brings in a person.

**Done when** the caller has a replacement number and pickup slot, or a ticket number and callback time.

**How it works**

| Step | Tool | Rule |
|---|---|---|
| Verify | verify_customer | No order detail is shared until phone and pincode match |
| Order status | get_order_status | Only for orders on the caller's account |
| Warranty | check_warranty | The caller's words map to one of six issues |
| Slots | get_pickup_slots | Only after the warranty check passes |
| Book | book_replacement | Only after a read-back and a clear yes |
| Ticket | raise_ticket, then Transfer Call | Damaged on arrival, wrong item, refund, angry caller, asks for a human |

**If a tool fails.** The agent says sorry, tries once more, then offers a ticket. It never invents a number or date.

**Built with.** Bolna, Deepgram nova-3, OpenAI gpt-4.1-mini, ElevenLabs eleven_flash_v2, and the class mock API.

**Test results.** See `test-log.csv`. Results are filled in as tests run.

**Known limits.** Transfer Call is set up and the agent starts it after reading the ticket number, but a connected transfer is not verified on a web call. Only the angry-caller handoff case has been tested. A pincode is a light identity check; a real launch should add a one-time SMS code. The consent rule lives in the prompt, so a production booking API should enforce it too.

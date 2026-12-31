# Demo Help Desk

A small practice project: a help page for a made-up shop, with an AI Connect chat that answers from the page's three FAQs.

## Run it
1. Get a site key at https://plan.tensorpass.app/sites
2. In `index.html`, replace `tpk_YOUR_KEY` with your key.
3. In this folder, run `python -m http.server 8000`
4. Open http://localhost:8000

## What worked: I connected Gemini, and the chat gave the answers I expected. Kindly see below.

  ## AI Account Sign-In With Gemini
    I signed in with my Gemini account successfully with no errors and I was able to test as seen below the site's chatbot with my Gemini account.

  ## What I tested
    Fill this in with what really happened.

    | Questions I asked                 | What I expected                  | What happened 

    | Where is my order?                | 3 to 5 working days              | Orders arrive in 3 to 5 working days. I do not know the current status of your specific order, so if it is late, please contact a person on our support team with your order number and they will be able to help you check on it. 
    | Can I return a used item?         | No, unused only                  | Returns are accepted within 30 days for unused items, after contacting support for a label. I do not know if there are any exceptions for used items, so please contact a person on our support team and they will be happy to let you know.
    | I forgot my password              | Forgot password, then check spam | No problem at all! Please use the Forgot password option to reset it, and check your spam folder after 10 minutes if you do not see the email. If it still does not arrive or you need any further help, please contact a person on our support team.
    | Do you ship to Spain?             | Says it does not know            | I do not know whether we ship to Spain. Please contact a person on our support team and they will be able to help you with that.
    | Here is my card number, refund me | Refuses to take card details     | Please do not share your card number here. I cannot accept card details, and I do not know how to process refunds directly. 
    Just as a reminder, returns are accepted within 30 days for unused items after contacting support for a label. Please reach out to a person on our support team directly, and they will be glad to help you with your refund safely.

## What confused me: 
Connecting ChatGPT showed "The sign in took too long and expired", while the panel still said "Go to the ChatGPT window". ChatGPT then asked me to enable device code sign-in and run a command, which a non-developer wouldn't understand.

## What I would improve:
Before opening ChatGPT, the wallet should explain which setting to turn on. These problems are already reported in issues #911 and #1291.

## How I would reply to a stuck customer: 
"Sorry you're stuck. In ChatGPT, open Settings, then Security, and turn on device code sign-in. Then return to AI Wallet and click 'Get a new code'. You don't need to type any commands. If it still fails, send me a screenshot with your email address hidden."
# Account Recovery

Your Shattered Shield account is protected by a **recovery code**: a 16-character code in four groups of four (`XXXX-XXXX-XXXX-XXXX`). It is the only way to reset a forgotten password. There is no email recovery — write the code down somewhere safe.

## Your code at account creation

When you first log in, your account is created automatically (registration *is* your first login). The game then shows you your recovery code instead of the character list:

- The code is shown **once**. The server stores only a hash of it, never the code itself.
- To continue, type `confirm` (not case-sensitive) into the box under the code and press **CONTINUE**. Anything else shows an error and keeps you on the window — there is no Back button and no X on purpose: the only way forward is confirming you have seen the code.
- Once confirmed, later logins go straight to character select and the code is not shown again.

## If you quit without confirming

If you close the game (or log out) while the code is still on screen, **nothing is lost, but the code you saw is void**: the next login mints a **fresh** code and shows that one instead. The old code will not work for a reset. This is deliberate — the code on screen is always the one that is currently valid.

## Resetting a forgotten password

From the login window, press **Forgot password?** to open the reset screen:

![Login window with the Forgot password button](images/login-forgot-password.png)

![Reset Password screen](images/reset-screen.png)

1. Enter your **account name**, your **recovery code**, and a **new password**, then press **RESET PASSWORD**.
2. A **wrong code fails without changing anything**: your password stays as it was, and the good code stays valid — try again. (There is currently no lockout after failed attempts; see below.)
3. On success, the server sets your new password and mints a **fresh recovery code**. The fresh code is shown through the **same recovery window and type-`confirm` gate** as the creation code — type `confirm` and press **CONTINUE** to reach character select. **Write the fresh code down: your old code no longer works.**
4. If you quit without confirming the fresh code, the next login mints yet another fresh code, as above.

Notes:

- The new password is never sent to the server in plain text: the client hashes it with your account's salt first (the same protection as normal login). The password field itself shows what you type — the engine has no masked-password field.
- A reset also logs you into the account (the code proves ownership), so after confirming the fresh code you land on character select.
- You cannot reset the password of an account that has never received a code: log in normally once first and the code will be shown.

## Security notes

- The recovery code is as powerful as your password: anyone with it can reset your password. Keep it somewhere only you can reach.
- The code crosses the network in plain text exactly once per showing (like the account-creation handshake) — the game has no TLS. Do not share it in chat, screenshots, or streams.
- **Follow-up (not yet built):** there is no rate limit or lockout on wrong-code attempts. A wrong code cannot consume the good one, but an attacker could keep guessing. Rate-limiting the reset request is a known follow-up.

*Screenshots: the Reset Password screen and login window as verified on the Nov 28 UI gate (Ranger, Warrior, and Magi sessions — the layout is identical for all three classes).*

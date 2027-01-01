# Whatsapp Service

Unlock the power of seamless communication with our WhatsApp service! 🚀 Send messages effortlessly using our
user-friendly REST API. Plus, meet our Sticker Converter Bot, adding a touch of fun to your chats! 🌟 Connect, converse,
and convert with ease – all in one place!

This service use <a href="https://github.com/WhiskeySockets/Baileys" target="_blank">Baileys</a> as core package

## Core Features

1. REST APIs send messages, including text, images, locations, etc
2. Sticker Bot

    > Bot for converting images to stickers.

3. View once downloader Bot

    > Bot for downloading view once messages.

4. View once forwarder Bot

    > Bot for forwarding view once messages to connected users.

5. Deleted message forwarder Bot
    > Bot for forwarding all deleted messages to connected users.

### Bot Triggers

1. Sticker Bot
    - Every WhatsApp image message appears with the caption `#sticker` or `#convert_sticker`. The bot then immediately
      converts and sends it to the sender.
    - Every WhatsApp image message replied with the caption `#sticker` or `#convert_sticker`. The bot then immediately
      converts and sends it to the sender.
2. View once downloader Bot
    - Every WhatsApp view once message appears with the caption `#download_view_once`. The bot then immediately converts
      and sends it to the
    - Every WhatsApp view once message replied with the caption `#download_view_once`. The bot then immediately converts
      and sends it to the sender.
3. View once forwarder Bot
    - Every view once message that appears is immediately converted and sent to the authenticated user.
    - NB. This is not the default bot, you should update the code to run it.
4. Deleted message forwarder
    - Every deleted messages will be automatically forwarded to the authenticated user along with the original content.
    - NB. This feature is exclusively supported with the database authentication method.

## Auth Method

1. File method
2. Database method (postgresql)

## How to use

1. Clone the repository.
2. Install dependencies.
3. Copy `example.env` to `.env` and replace the values with the required configurations.
4. Run the application.
5. Link WhatsApp to the application via the QR code displayed in the terminal (set the environment variable QR_TERMINAL
   to true).
6. The application is connected.
7. The application is ready, and the bot is listening for new messages.
Fri Feb 14 00:22:12 UTC 2025 <3 from Aetheriszk
Mon Feb 17 00:23:56 UTC 2025 <3 from Aetheriszk
Tue Feb 18 00:22:13 UTC 2025 <3 from Aetheriszk
Wed Feb 19 00:22:32 UTC 2025 <3 from Aetheriszk
Thu Feb 20 00:22:24 UTC 2025 <3 from Aetheriszk
Fri Feb 21 00:22:39 UTC 2025 <3 from Aetheriszk
Mon Feb 24 00:23:44 UTC 2025 <3 from Aetheriszk
Tue Feb 25 00:23:03 UTC 2025 <3 from Aetheriszk
Wed Feb 26 00:22:53 UTC 2025 <3 from Aetheriszk
Thu Feb 27 00:23:00 UTC 2025 <3 from Aetheriszk
Fri Feb 28 00:22:54 UTC 2025 <3 from Aetheriszk
Mon Mar  3 00:24:10 UTC 2025 <3 from Aetheriszk
Tue Mar  4 00:23:05 UTC 2025 <3 from Aetheriszk
Wed Mar  5 00:23:10 UTC 2025 <3 from Aetheriszk
Thu Mar  6 00:23:22 UTC 2025 <3 from Aetheriszk
Fri Mar  7 00:23:13 UTC 2025 <3 from Aetheriszk
Mon Mar 10 00:20:09 UTC 2025 <3 from Aetheriszk
Tue Mar 11 00:23:19 UTC 2025 <3 from Aetheriszk
Wed Mar 12 00:23:05 UTC 2025 <3 from Aetheriszk
Thu Mar 13 00:23:38 UTC 2025 <3 from Aetheriszk
Fri Mar 14 00:22:54 UTC 2025 <3 from Aetheriszk
Mon Mar 17 00:24:43 UTC 2025 <3 from Aetheriszk
Tue Mar 18 00:23:30 UTC 2025 <3 from Aetheriszk
Wed Mar 19 00:23:39 UTC 2025 <3 from Aetheriszk
Thu Mar 20 00:23:13 UTC 2025 <3 from Aetheriszk
Fri Mar 21 00:23:42 UTC 2025 <3 from Aetheriszk
Mon Mar 24 00:24:55 UTC 2025 <3 from Aetheriszk
Tue Mar 25 00:24:14 UTC 2025 <3 from Aetheriszk
Wed Mar 26 00:23:50 UTC 2025 <3 from Aetheriszk
Thu Mar 27 00:23:46 UTC 2025 <3 from Aetheriszk
Fri Mar 28 00:23:45 UTC 2025 <3 from Aetheriszk
Mon Mar 31 00:25:42 UTC 2025 <3 from Aetheriszk
Tue Apr  1 00:27:43 UTC 2025 <3 from Aetheriszk
Wed Apr  2 00:24:25 UTC 2025 <3 from Aetheriszk
Thu Apr  3 00:23:42 UTC 2025 <3 from Aetheriszk
Fri Apr  4 00:23:51 UTC 2025 <3 from Aetheriszk
Mon Apr  7 00:25:00 UTC 2025 <3 from Aetheriszk
Tue Apr  8 00:23:47 UTC 2025 <3 from Aetheriszk
Wed Apr  9 00:24:12 UTC 2025 <3 from Aetheriszk
Thu Apr 10 00:23:58 UTC 2025 <3 from Aetheriszk
Fri Apr 11 00:24:31 UTC 2025 <3 from Aetheriszk
Mon Apr 14 00:26:03 UTC 2025 <3 from Aetheriszk
Tue Apr 15 00:25:00 UTC 2025 <3 from Aetheriszk
Wed Apr 16 00:24:49 UTC 2025 <3 from Aetheriszk
Thu Apr 17 00:24:20 UTC 2025 <3 from Aetheriszk
Fri Apr 18 00:24:14 UTC 2025 <3 from Aetheriszk
Mon Apr 21 00:26:21 UTC 2025 <3 from Aetheriszk
Tue Apr 22 00:24:47 UTC 2025 <3 from Aetheriszk
Wed Apr 23 00:24:44 UTC 2025 <3 from Aetheriszk
Thu Apr 24 00:24:41 UTC 2025 <3 from Aetheriszk
Fri Apr 25 00:24:59 UTC 2025 <3 from Aetheriszk
Mon Apr 28 00:26:06 UTC 2025 <3 from Aetheriszk
Tue Apr 29 00:24:57 UTC 2025 <3 from Aetheriszk
Wed Apr 30 00:24:56 UTC 2025 <3 from Aetheriszk
Thu May  1 00:28:07 UTC 2025 <3 from Aetheriszk
Fri May  2 00:24:57 UTC 2025 <3 from Aetheriszk
Mon May  5 00:27:07 UTC 2025 <3 from Aetheriszk
Tue May  6 00:25:08 UTC 2025 <3 from Aetheriszk
Wed May  7 00:25:20 UTC 2025 <3 from Aetheriszk
Thu May  8 00:25:20 UTC 2025 <3 from Aetheriszk
Fri May  9 00:25:37 UTC 2025 <3 from Aetheriszk
Mon May 12 00:27:30 UTC 2025 <3 from Aetheriszk
Tue May 13 00:25:44 UTC 2025 <3 from Aetheriszk
Wed May 14 00:25:35 UTC 2025 <3 from Aetheriszk
Thu May 15 00:24:26 UTC 2025 <3 from Aetheriszk
Fri May 16 00:25:37 UTC 2025 <3 from Aetheriszk
Mon May 19 00:27:16 UTC 2025 <3 from Aetheriszk
Tue May 20 00:26:24 UTC 2025 <3 from Aetheriszk
Wed May 21 00:26:04 UTC 2025 <3 from Aetheriszk
Thu May 22 00:25:23 UTC 2025 <3 from Aetheriszk
Fri May 23 00:25:54 UTC 2025 <3 from Aetheriszk
Mon May 26 00:26:37 UTC 2025 <3 from Aetheriszk
Tue May 27 00:25:15 UTC 2025 <3 from Aetheriszk
Wed May 28 00:25:42 UTC 2025 <3 from Aetheriszk
Thu May 29 00:25:46 UTC 2025 <3 from Aetheriszk
Fri May 30 00:25:44 UTC 2025 <3 from Aetheriszk
Mon Jun  2 00:27:29 UTC 2025 <3 from Aetheriszk
Tue Jun  3 00:26:38 UTC 2025 <3 from Aetheriszk
Wed Jun  4 00:26:13 UTC 2025 <3 from Aetheriszk
Thu Jun  5 00:25:50 UTC 2025 <3 from Aetheriszk
Fri Jun  6 00:25:43 UTC 2025 <3 from Aetheriszk
Mon Jun  9 00:27:57 UTC 2025 <3 from Aetheriszk
Tue Jun 10 00:26:09 UTC 2025 <3 from Aetheriszk
Wed Jun 11 00:26:13 UTC 2025 <3 from Aetheriszk
Thu Jun 12 00:25:49 UTC 2025 <3 from Aetheriszk
Fri Jun 13 00:26:14 UTC 2025 <3 from Aetheriszk
Mon Jun 16 00:27:35 UTC 2025 <3 from Aetheriszk
Tue Jun 17 00:26:19 UTC 2025 <3 from Aetheriszk
Wed Jun 18 00:26:11 UTC 2025 <3 from Aetheriszk
Thu Jun 19 00:26:36 UTC 2025 <3 from Aetheriszk
Fri Jun 20 00:26:04 UTC 2025 <3 from Aetheriszk
Mon Jun 23 00:28:25 UTC 2025 <3 from Aetheriszk
Tue Jun 24 00:26:21 UTC 2025 <3 from Aetheriszk
Wed Jun 25 00:26:39 UTC 2025 <3 from Aetheriszk
Thu Jun 26 00:26:17 UTC 2025 <3 from Aetheriszk
Fri Jun 27 00:26:44 UTC 2025 <3 from Aetheriszk
Mon Jun 30 00:28:19 UTC 2025 <3 from Aetheriszk
Tue Jul  1 00:30:37 UTC 2025 <3 from Aetheriszk
Wed Jul  2 00:26:18 UTC 2025 <3 from Aetheriszk
Thu Jul  3 00:26:45 UTC 2025 <3 from Aetheriszk
Fri Jul  4 00:26:10 UTC 2025 <3 from Aetheriszk
Mon Jul  7 00:28:55 UTC 2025 <3 from Aetheriszk
Tue Jul  8 00:26:21 UTC 2025 <3 from Aetheriszk
Wed Jul  9 00:27:22 UTC 2025 <3 from Aetheriszk
Thu Jul 10 00:26:48 UTC 2025 <3 from Aetheriszk
Fri Jul 11 00:27:09 UTC 2025 <3 from Aetheriszk
Mon Jul 14 00:29:09 UTC 2025 <3 from Aetheriszk
Tue Jul 15 00:27:53 UTC 2025 <3 from Aetheriszk
Wed Jul 16 00:27:28 UTC 2025 <3 from Aetheriszk
Thu Jul 17 00:28:06 UTC 2025 <3 from Aetheriszk
Fri Jul 18 00:27:19 UTC 2025 <3 from Aetheriszk
Mon Jul 21 00:29:52 UTC 2025 <3 from Aetheriszk
Tue Jul 22 00:28:05 UTC 2025 <3 from Aetheriszk
Wed Jul 23 00:28:03 UTC 2025 <3 from Aetheriszk
Thu Jul 24 00:28:06 UTC 2025 <3 from Aetheriszk
Fri Jul 25 00:27:58 UTC 2025 <3 from Aetheriszk
Mon Jul 28 00:30:15 UTC 2025 <3 from Aetheriszk
Tue Jul 29 00:30:43 UTC 2025 <3 from Aetheriszk
Wed Jul 30 00:28:19 UTC 2025 <3 from Aetheriszk
Thu Jul 31 00:28:14 UTC 2025 <3 from Aetheriszk
Fri Aug  1 00:32:12 UTC 2025 <3 from Aetheriszk
Mon Aug  4 00:30:58 UTC 2025 <3 from Aetheriszk
Tue Aug  5 00:28:53 UTC 2025 <3 from Aetheriszk
Wed Aug  6 00:28:45 UTC 2025 <3 from Aetheriszk
Thu Aug  7 00:28:44 UTC 2025 <3 from Aetheriszk
Fri Aug  8 00:28:24 UTC 2025 <3 from Aetheriszk
Mon Aug 11 00:29:33 UTC 2025 <3 from Aetheriszk
Tue Aug 12 00:26:12 UTC 2025 <3 from Aetheriszk
Wed Aug 13 00:26:46 UTC 2025 <3 from Aetheriszk
Thu Aug 14 00:26:32 UTC 2025 <3 from Aetheriszk
Fri Aug 15 00:27:22 UTC 2025 <3 from Aetheriszk
Mon Aug 18 00:29:03 UTC 2025 <3 from Aetheriszk
Tue Aug 19 00:26:04 UTC 2025 <3 from Aetheriszk
Wed Aug 20 00:24:49 UTC 2025 <3 from Aetheriszk
Thu Aug 21 00:24:15 UTC 2025 <3 from Aetheriszk
Fri Aug 22 00:25:02 UTC 2025 <3 from Aetheriszk
Mon Aug 25 00:26:34 UTC 2025 <3 from Aetheriszk
Tue Aug 26 00:25:07 UTC 2025 <3 from Aetheriszk
Wed Aug 27 00:24:59 UTC 2025 <3 from Aetheriszk
Thu Aug 28 00:24:38 UTC 2025 <3 from Aetheriszk
Fri Aug 29 00:25:17 UTC 2025 <3 from Aetheriszk
Mon Sep  1 00:30:51 UTC 2025 <3 from Aetheriszk
Tue Sep  2 00:24:54 UTC 2025 <3 from Aetheriszk
Wed Sep  3 00:23:23 UTC 2025 <3 from Aetheriszk
Thu Sep  4 00:23:19 UTC 2025 <3 from Aetheriszk
Fri Sep  5 00:24:33 UTC 2025 <3 from Aetheriszk
Mon Sep  8 00:25:59 UTC 2025 <3 from Aetheriszk
Tue Sep  9 00:24:46 UTC 2025 <3 from Aetheriszk
Wed Sep 10 00:23:33 UTC 2025 <3 from Aetheriszk
Thu Sep 11 00:24:13 UTC 2025 <3 from Aetheriszk
Fri Sep 12 00:23:42 UTC 2025 <3 from Aetheriszk
Mon Sep 15 00:26:21 UTC 2025 <3 from Aetheriszk
Tue Sep 16 00:23:43 UTC 2025 <3 from Aetheriszk
Wed Sep 17 00:24:36 UTC 2025 <3 from Aetheriszk
Thu Sep 18 00:23:18 UTC 2025 <3 from Aetheriszk
Fri Sep 19 00:24:36 UTC 2025 <3 from Aetheriszk
Mon Sep 22 00:26:54 UTC 2025 <3 from Aetheriszk
Tue Sep 23 00:24:21 UTC 2025 <3 from Aetheriszk
Wed Sep 24 00:24:41 UTC 2025 <3 from Aetheriszk
Thu Sep 25 00:24:47 UTC 2025 <3 from Aetheriszk
Fri Sep 26 00:24:05 UTC 2025 <3 from Aetheriszk
Mon Sep 29 00:25:35 UTC 2025 <3 from Aetheriszk
Tue Sep 30 00:24:43 UTC 2025 <3 from Aetheriszk
Wed Oct  1 00:27:58 UTC 2025 <3 from Aetheriszk
Thu Oct  2 00:23:45 UTC 2025 <3 from Aetheriszk
Fri Oct  3 00:23:38 UTC 2025 <3 from Aetheriszk
Mon Oct  6 00:25:09 UTC 2025 <3 from Aetheriszk
Tue Oct  7 00:24:21 UTC 2025 <3 from Aetheriszk
Wed Oct  8 00:24:08 UTC 2025 <3 from Aetheriszk
Thu Oct  9 00:24:06 UTC 2025 <3 from Aetheriszk
Fri Oct 10 00:24:29 UTC 2025 <3 from Aetheriszk
Mon Oct 13 00:26:30 UTC 2025 <3 from Aetheriszk
Tue Oct 14 00:23:56 UTC 2025 <3 from Aetheriszk
Wed Oct 15 00:25:07 UTC 2025 <3 from Aetheriszk
Thu Oct 16 00:25:20 UTC 2025 <3 from Aetheriszk
Fri Oct 17 00:24:58 UTC 2025 <3 from Aetheriszk
Mon Oct 20 00:27:17 UTC 2025 <3 from Aetheriszk
Tue Oct 21 00:25:18 UTC 2025 <3 from Aetheriszk
Wed Oct 22 00:26:09 UTC 2025 <3 from Aetheriszk
Thu Oct 23 00:25:01 UTC 2025 <3 from Aetheriszk
Fri Oct 24 00:23:26 UTC 2025 <3 from Aetheriszk
Mon Oct 27 00:27:58 UTC 2025 <3 from Aetheriszk
Tue Oct 28 00:24:38 UTC 2025 <3 from Aetheriszk
Wed Oct 29 00:26:30 UTC 2025 <3 from Aetheriszk
Thu Oct 30 00:26:27 UTC 2025 <3 from Aetheriszk
Fri Oct 31 00:25:25 UTC 2025 <3 from Aetheriszk
Mon Nov  3 00:27:20 UTC 2025 <3 from Aetheriszk
Tue Nov  4 00:25:42 UTC 2025 <3 from Aetheriszk
Wed Nov  5 00:26:34 UTC 2025 <3 from Aetheriszk
Thu Nov  6 00:26:01 UTC 2025 <3 from Aetheriszk
Fri Nov  7 00:26:21 UTC 2025 <3 from Aetheriszk
Mon Nov 10 00:27:39 UTC 2025 <3 from Aetheriszk
Tue Nov 11 00:26:55 UTC 2025 <3 from Aetheriszk
Wed Nov 12 00:26:27 UTC 2025 <3 from Aetheriszk
Thu Nov 13 00:26:18 UTC 2025 <3 from Aetheriszk
Fri Nov 14 00:26:39 UTC 2025 <3 from Aetheriszk
Mon Nov 17 00:27:00 UTC 2025 <3 from Aetheriszk
Tue Nov 18 00:26:12 UTC 2025 <3 from Aetheriszk
Wed Nov 19 00:26:46 UTC 2025 <3 from Aetheriszk
Thu Nov 20 00:25:54 UTC 2025 <3 from Aetheriszk
Fri Nov 21 00:25:44 UTC 2025 <3 from Aetheriszk
Mon Nov 24 00:28:24 UTC 2025 <3 from Aetheriszk
Tue Nov 25 00:24:49 UTC 2025 <3 from Aetheriszk
Wed Nov 26 00:26:31 UTC 2025 <3 from Aetheriszk
Thu Nov 27 00:26:12 UTC 2025 <3 from Aetheriszk
Fri Nov 28 00:25:26 UTC 2025 <3 from Aetheriszk
Mon Dec  1 00:32:48 UTC 2025 <3 from Aetheriszk
Tue Dec  2 00:26:40 UTC 2025 <3 from Aetheriszk
Wed Dec  3 00:26:16 UTC 2025 <3 from Aetheriszk
Thu Dec  4 00:27:06 UTC 2025 <3 from Aetheriszk
Fri Dec  5 00:27:17 UTC 2025 <3 from Aetheriszk
Mon Dec  8 00:27:58 UTC 2025 <3 from Aetheriszk
Tue Dec  9 00:27:25 UTC 2025 <3 from Aetheriszk
Wed Dec 10 00:28:27 UTC 2025 <3 from Aetheriszk
Thu Dec 11 00:27:41 UTC 2025 <3 from Aetheriszk
Fri Dec 12 00:27:29 UTC 2025 <3 from Aetheriszk
Mon Dec 15 00:29:46 UTC 2025 <3 from Aetheriszk
Tue Dec 16 00:28:16 UTC 2025 <3 from Aetheriszk
Wed Dec 17 00:27:15 UTC 2025 <3 from Aetheriszk
Thu Dec 18 00:24:31 UTC 2025 <3 from Aetheriszk
Fri Dec 19 00:28:11 UTC 2025 <3 from Aetheriszk
Mon Dec 22 00:29:32 UTC 2025 <3 from Aetheriszk
Tue Dec 23 00:28:02 UTC 2025 <3 from Aetheriszk
Wed Dec 24 00:28:03 UTC 2025 <3 from Aetheriszk
Thu Dec 25 00:27:42 UTC 2025 <3 from Aetheriszk
Fri Dec 26 00:27:59 UTC 2025 <3 from Aetheriszk
Mon Dec 29 00:30:39 UTC 2025 <3 from Aetheriszk
Tue Dec 30 00:28:10 UTC 2025 <3 from Aetheriszk
Wed Dec 31 00:28:46 UTC 2025 <3 from Aetheriszk
Thu Jan  1 00:32:05 UTC 2026 <3 from Aetheriszk
Fri Jan  2 00:28:47 UTC 2026 <3 from Aetheriszk
Mon Jan  5 00:31:10 UTC 2026 <3 from Aetheriszk
Tue Jan  6 00:28:37 UTC 2026 <3 from Aetheriszk
Wed Jan  7 00:27:28 UTC 2026 <3 from Aetheriszk
Thu Jan  8 00:28:51 UTC 2026 <3 from Aetheriszk
Fri Jan  9 00:28:35 UTC 2026 <3 from Aetheriszk
Mon Jan 12 00:30:05 UTC 2026 <3 from Aetheriszk
Tue Jan 13 00:24:39 UTC 2026 <3 from Aetheriszk
Wed Jan 14 00:29:28 UTC 2026 <3 from Aetheriszk
Thu Jan 15 00:26:34 UTC 2026 <3 from Aetheriszk
Fri Jan 16 00:29:13 UTC 2026 <3 from Aetheriszk
Mon Jan 19 00:30:52 UTC 2026 <3 from Aetheriszk
Tue Jan 20 00:27:56 UTC 2026 <3 from Aetheriszk
Wed Jan 21 00:29:30 UTC 2026 <3 from Aetheriszk
Thu Jan 22 00:30:35 UTC 2026 <3 from Aetheriszk
Fri Jan 23 00:29:23 UTC 2026 <3 from Aetheriszk
Mon Jan 26 00:31:32 UTC 2026 <3 from Aetheriszk
Tue Jan 27 00:30:39 UTC 2026 <3 from Aetheriszk
Wed Jan 28 00:29:06 UTC 2026 <3 from Aetheriszk
Thu Jan 29 00:33:06 UTC 2026 <3 from Aetheriszk
Fri Jan 30 00:33:09 UTC 2026 <3 from Aetheriszk
Mon Feb  2 00:35:25 UTC 2026 <3 from Aetheriszk
Tue Feb  3 00:35:43 UTC 2026 <3 from Aetheriszk
Wed Feb  4 00:32:11 UTC 2026 <3 from Aetheriszk
Thu Feb  5 00:35:20 UTC 2026 <3 from Aetheriszk
Fri Feb  6 00:32:33 UTC 2026 <3 from Aetheriszk
Mon Feb  9 00:36:30 UTC 2026 <3 from Aetheriszk
Tue Feb 10 00:41:06 UTC 2026 <3 from Aetheriszk
Wed Feb 11 00:40:06 UTC 2026 <3 from Aetheriszk
Thu Feb 12 00:34:47 UTC 2026 <3 from Aetheriszk
Fri Feb 13 00:37:31 UTC 2026 <3 from Aetheriszk
Mon Feb 16 00:36:04 UTC 2026 <3 from Aetheriszk
Tue Feb 17 00:35:25 UTC 2026 <3 from Aetheriszk
Wed Feb 18 00:35:54 UTC 2026 <3 from Aetheriszk
Thu Feb 19 00:36:08 UTC 2026 <3 from Aetheriszk
Fri Feb 20 00:33:10 UTC 2026 <3 from Aetheriszk
Mon Feb 23 00:35:51 UTC 2026 <3 from Aetheriszk
Tue Feb 24 00:33:32 UTC 2026 <3 from Aetheriszk
Wed Feb 25 00:37:06 UTC 2026 <3 from Aetheriszk
Thu Feb 26 00:32:56 UTC 2026 <3 from Aetheriszk
Fri Feb 27 00:35:21 UTC 2026 <3 from Aetheriszk
Mon Mar  2 00:34:34 UTC 2026 <3 from Aetheriszk
Tue Mar  3 00:35:16 UTC 2026 <3 from Aetheriszk
Wed Mar  4 00:33:39 UTC 2026 <3 from Aetheriszk
Thu Mar  5 00:34:32 UTC 2026 <3 from Aetheriszk
Fri Mar  6 00:38:27 UTC 2026 <3 from Aetheriszk
Mon Mar  9 00:35:09 UTC 2026 <3 from Aetheriszk
Tue Mar 10 00:31:26 UTC 2026 <3 from Aetheriszk
Wed Mar 11 00:32:07 UTC 2026 <3 from Aetheriszk
Thu Mar 12 00:29:38 UTC 2026 <3 from Aetheriszk
Fri Mar 13 00:34:29 UTC 2026 <3 from Aetheriszk
Mon Mar 16 00:40:02 UTC 2026 <3 from Aetheriszk
Tue Mar 17 00:34:12 UTC 2026 <3 from Aetheriszk
Wed Mar 18 00:36:37 UTC 2026 <3 from Aetheriszk
Thu Mar 19 00:36:50 UTC 2026 <3 from Aetheriszk
Fri Mar 20 00:35:08 UTC 2026 <3 from Aetheriszk
Mon Mar 23 00:38:39 UTC 2026 <3 from Aetheriszk
Tue Mar 24 00:32:07 UTC 2026 <3 from Aetheriszk
Wed Mar 25 00:36:10 UTC 2026 <3 from Aetheriszk
Thu Mar 26 00:38:45 UTC 2026 <3 from Aetheriszk
Fri Mar 27 00:39:11 UTC 2026 <3 from Aetheriszk
Mon Mar 30 00:41:06 UTC 2026 <3 from Aetheriszk
Tue Mar 31 00:38:56 UTC 2026 <3 from Aetheriszk
Wed Apr  1 00:43:30 UTC 2026 <3 from Aetheriszk
Thu Apr  2 00:37:11 UTC 2026 <3 from Aetheriszk
Fri Apr  3 00:39:23 UTC 2026 <3 from Aetheriszk
Mon Apr  6 00:41:27 UTC 2026 <3 from Aetheriszk
Tue Apr  7 00:40:33 UTC 2026 <3 from Aetheriszk
Wed Apr  8 00:40:45 UTC 2026 <3 from Aetheriszk
Thu Apr  9 00:33:59 UTC 2026 <3 from Aetheriszk
Fri Apr 10 00:40:11 UTC 2026 <3 from Aetheriszk
Mon Apr 13 00:44:35 UTC 2026 <3 from Aetheriszk
Tue Apr 14 00:45:11 UTC 2026 <3 from Aetheriszk
Wed Apr 15 00:44:57 UTC 2026 <3 from Aetheriszk
Thu Apr 16 00:46:17 UTC 2026 <3 from Aetheriszk
Fri Apr 17 00:44:27 UTC 2026 <3 from Aetheriszk
Mon Apr 20 00:45:01 UTC 2026 <3 from Aetheriszk
Tue Apr 21 00:44:53 UTC 2026 <3 from Aetheriszk
Wed Apr 22 00:42:05 UTC 2026 <3 from Aetheriszk
Thu Apr 23 00:46:37 UTC 2026 <3 from Aetheriszk
Fri Apr 24 00:46:56 UTC 2026 <3 from Aetheriszk
Mon Apr 27 00:47:24 UTC 2026 <3 from Aetheriszk
Tue Apr 28 00:49:37 UTC 2026 <3 from Aetheriszk
Wed Apr 29 00:50:52 UTC 2026 <3 from Aetheriszk
Thu Apr 30 00:50:48 UTC 2026 <3 from Aetheriszk
Fri May  1 00:54:09 UTC 2026 <3 from Aetheriszk
Mon May  4 00:50:42 UTC 2026 <3 from Aetheriszk
Tue May  5 00:47:06 UTC 2026 <3 from Aetheriszk
Wed May  6 00:46:22 UTC 2026 <3 from Aetheriszk
Thu May  7 00:50:10 UTC 2026 <3 from Aetheriszk
Fri May  8 00:50:31 UTC 2026 <3 from Aetheriszk
Mon May 11 00:54:04 UTC 2026 <3 from Aetheriszk
Tue May 12 00:48:54 UTC 2026 <3 from Aetheriszk
Wed May 13 00:53:35 UTC 2026 <3 from Aetheriszk
Thu May 14 00:55:07 UTC 2026 <3 from Aetheriszk
Fri May 15 00:52:38 UTC 2026 <3 from Aetheriszk
Mon May 18 00:56:27 UTC 2026 <3 from Aetheriszk
Tue May 19 00:56:46 UTC 2026 <3 from Aetheriszk
Wed May 20 00:58:40 UTC 2026 <3 from Aetheriszk
Thu May 21 00:58:33 UTC 2026 <3 from Aetheriszk
Fri May 22 00:56:31 UTC 2026 <3 from Aetheriszk
Mon May 25 00:58:52 UTC 2026 <3 from Aetheriszk
Tue May 26 00:55:43 UTC 2026 <3 from Aetheriszk
Wed May 27 00:58:17 UTC 2026 <3 from Aetheriszk
Thu May 28 00:52:47 UTC 2026 <3 from Aetheriszk
Fri May 29 01:00:16 UTC 2026 <3 from Aetheriszk
Mon Jun  1 01:04:34 UTC 2026 <3 from Aetheriszk
Tue Jun  2 01:03:22 UTC 2026 <3 from Aetheriszk
Wed Jun  3 01:10:06 UTC 2026 <3 from Aetheriszk
Thu Jun  4 01:09:54 UTC 2026 <3 from Aetheriszk
Fri Jun  5 01:00:55 UTC 2026 <3 from Aetheriszk
Mon Jun  8 01:04:20 UTC 2026 <3 from Aetheriszk
Tue Jun  9 00:56:44 UTC 2026 <3 from Aetheriszk
Wed Jun 10 01:03:09 UTC 2026 <3 from Aetheriszk
Thu Jun 11 01:02:47 UTC 2026 <3 from Aetheriszk
Fri Jun 12 01:06:13 UTC 2026 <3 from Aetheriszk
Mon Jun 15 01:08:06 UTC 2026 <3 from Aetheriszk
Tue Jun 16 01:11:55 UTC 2026 <3 from Aetheriszk
Wed Jun 17 01:06:13 UTC 2026 <3 from Aetheriszk
Thu Jun 18 01:05:54 UTC 2026 <3 from Aetheriszk
Fri Jun 19 01:11:08 UTC 2026 <3 from Aetheriszk
Mon Jun 22 01:07:00 UTC 2026 <3 from Aetheriszk
Tue Jun 23 00:56:39 UTC 2026 <3 from Aetheriszk
Wed Jun 24 00:54:09 UTC 2026 <3 from Aetheriszk
Thu Jun 25 00:58:25 UTC 2026 <3 from Aetheriszk
Fri Jun 26 01:00:57 UTC 2026 <3 from Aetheriszk
Mon Jun 29 01:02:03 UTC 2026 <3 from Aetheriszk
Tue Jun 30 00:58:22 UTC 2026 <3 from Aetheriszk
Wed Jul  1 01:02:18 UTC 2026 <3 from Aetheriszk
Thu Jul  2 00:58:15 UTC 2026 <3 from Aetheriszk
Fri Jul  3 03:27:51 UTC 2026 <3 from Aetheriszk
Mon Jul  6 03:44:48 UTC 2026 <3 from Aetheriszk
Tue Jul  7 03:36:01 UTC 2026 <3 from Aetheriszk
Wed Jul  8 02:51:09 UTC 2026 <3 from Aetheriszk
Thu Jul  9 03:29:29 UTC 2026 <3 from Aetheriszk
Fri Jul 10 03:31:34 UTC 2026 <3 from Aetheriszk
Mon Jul 13 02:56:55 UTC 2026 <3 from Aetheriszk
Tue Jul 14 02:38:32 UTC 2026 <3 from Aetheriszk
Wed Jul 15 02:36:47 UTC 2026 <3 from Aetheriszk
Thu Jul 16 02:44:30 UTC 2026 <3 from Aetheriszk
Fri Jul 17 02:46:54 UTC 2026 <3 from Aetheriszk
Mon Jul 20 03:21:21 UTC 2026 <3 from Aetheriszk
Tue Jul 21 02:49:33 UTC 2026 <3 from Aetheriszk
Wed Jul 22 02:47:32 UTC 2026 <3 from Aetheriszk
Thu Jul 23 02:53:30 UTC 2026 <3 from Aetheriszk
Fri Jul 24 02:48:17 UTC 2026 <3 from Aetheriszk
Mon Jul 27 03:21:28 UTC 2026 <3 from Aetheriszk
Tue Jul 28 02:39:47 UTC 2026 <3 from Aetheriszk
Wed Jul 29 02:46:22 UTC 2026 <3 from Aetheriszk
Thu Jul 30 02:31:38 UTC 2026 <3 from Aetheriszk
Fri Jul 31 02:56:48 UTC 2026 <3 from Aetheriszk
Mon Aug  3 02:56:46 UTC 2026 <3 from Aetheriszk
Tue Aug  4 02:41:31 UTC 2026 <3 from Aetheriszk
Wed Aug  5 02:39:47 UTC 2026 <3 from Aetheriszk
Thu Aug  6 02:41:56 UTC 2026 <3 from Aetheriszk
Fri Aug  7 02:44:11 UTC 2026 <3 from Aetheriszk
Mon Aug 10 01:55:44 UTC 2026 <3 from Aetheriszk
Tue Aug 11 01:51:24 UTC 2026 <3 from Aetheriszk
Wed Aug 12 02:04:01 UTC 2026 <3 from Aetheriszk
Thu Aug 13 02:06:09 UTC 2026 <3 from Aetheriszk
Fri Aug 14 02:04:16 UTC 2026 <3 from Aetheriszk
Mon Aug 17 01:20:27 UTC 2026 <3 from Aetheriszk
Tue Aug 18 01:17:44 UTC 2026 <3 from Aetheriszk
Wed Aug 19 01:19:16 UTC 2026 <3 from Aetheriszk
Thu Aug 20 01:18:43 UTC 2026 <3 from Aetheriszk
Fri Aug 21 01:22:32 UTC 2026 <3 from Aetheriszk
Mon Aug 24 01:22:41 UTC 2026 <3 from Aetheriszk
Tue Aug 25 01:19:57 UTC 2026 <3 from Aetheriszk
Wed Aug 26 01:23:09 UTC 2026 <3 from Aetheriszk
Thu Aug 27 08:06:48 UTC 2026 <3 from Aetheriszk
Fri Aug 28 10:09:35 UTC 2026 <3 from Aetheriszk
Mon Aug 31 04:21:21 UTC 2026 <3 from Aetheriszk
Tue Sep  1 04:05:50 UTC 2026 <3 from Aetheriszk
Wed Sep  2 03:27:48 UTC 2026 <3 from Aetheriszk
Thu Sep  3 03:29:27 UTC 2026 <3 from Aetheriszk
Fri Sep  4 03:27:26 UTC 2026 <3 from Aetheriszk
Mon Sep  7 03:29:21 UTC 2026 <3 from Aetheriszk
Tue Sep  8 03:34:51 UTC 2026 <3 from Aetheriszk
Wed Sep  9 03:39:34 UTC 2026 <3 from Aetheriszk
Thu Sep 10 03:37:11 UTC 2026 <3 from Aetheriszk
Fri Sep 11 03:35:13 UTC 2026 <3 from Aetheriszk
Mon Sep 14 03:55:01 UTC 2026 <3 from Aetheriszk
Tue Sep 15 03:54:40 UTC 2026 <3 from Aetheriszk
Wed Sep 16 03:51:51 UTC 2026 <3 from Aetheriszk
Thu Sep 17 03:57:00 UTC 2026 <3 from Aetheriszk
Fri Sep 18 03:44:07 UTC 2026 <3 from Aetheriszk
Mon Sep 21 03:54:22 UTC 2026 <3 from Aetheriszk
Tue Sep 22 03:51:31 UTC 2026 <3 from Aetheriszk
Wed Sep 23 03:49:28 UTC 2026 <3 from Aetheriszk
Thu Sep 24 03:41:35 UTC 2026 <3 from Aetheriszk
Fri Sep 25 03:57:44 UTC 2026 <3 from Aetheriszk
Mon Sep 28 04:16:58 UTC 2026 <3 from Aetheriszk
Tue Sep 29 04:48:02 UTC 2026 <3 from Aetheriszk
Wed Sep 30 04:34:10 UTC 2026 <3 from Aetheriszk
Thu Oct  1 04:45:15 UTC 2026 <3 from Aetheriszk
Fri Oct  2 04:36:40 UTC 2026 <3 from Aetheriszk
Mon Oct  5 04:38:23 UTC 2026 <3 from Aetheriszk
Tue Oct  6 05:24:37 UTC 2026 <3 from Aetheriszk
Wed Oct  7 04:53:37 UTC 2026 <3 from Aetheriszk
Thu Oct  8 05:03:55 UTC 2026 <3 from Aetheriszk
Fri Oct  9 05:06:52 UTC 2026 <3 from Aetheriszk
Mon Oct 12 04:54:27 UTC 2026 <3 from Aetheriszk
Tue Oct 13 05:56:14 UTC 2026 <3 from Aetheriszk
Wed Oct 14 03:59:03 UTC 2026 <3 from Aetheriszk
Thu Oct 15 03:40:59 UTC 2026 <3 from Aetheriszk
Fri Oct 16 03:37:14 UTC 2026 <3 from Aetheriszk
Mon Oct 19 03:44:21 UTC 2026 <3 from Aetheriszk
Tue Oct 20 03:55:34 UTC 2026 <3 from Aetheriszk
Wed Oct 21 03:45:12 UTC 2026 <3 from Aetheriszk
Thu Oct 22 03:44:54 UTC 2026 <3 from Aetheriszk
Fri Oct 23 03:49:22 UTC 2026 <3 from Aetheriszk
Mon Oct 26 03:45:35 UTC 2026 <3 from Aetheriszk
Tue Oct 27 04:08:30 UTC 2026 <3 from Aetheriszk
Wed Oct 28 04:36:28 UTC 2026 <3 from Aetheriszk
Thu Oct 29 04:50:47 UTC 2026 <3 from Aetheriszk
Fri Oct 30 04:50:41 UTC 2026 <3 from Aetheriszk
Mon Nov  2 04:56:47 UTC 2026 <3 from Aetheriszk
Tue Nov  3 05:45:26 UTC 2026 <3 from Aetheriszk
Wed Nov  4 05:20:16 UTC 2026 <3 from Aetheriszk
Thu Nov  5 05:39:37 UTC 2026 <3 from Aetheriszk
Fri Nov  6 05:36:48 UTC 2026 <3 from Aetheriszk
Mon Nov  9 05:09:05 UTC 2026 <3 from Aetheriszk
Tue Nov 10 06:24:50 UTC 2026 <3 from Aetheriszk
Wed Nov 11 05:10:38 UTC 2026 <3 from Aetheriszk
Thu Nov 12 06:14:25 UTC 2026 <3 from Aetheriszk
Fri Nov 13 05:36:16 UTC 2026 <3 from Aetheriszk
Mon Nov 16 05:22:12 UTC 2026 <3 from Aetheriszk
Tue Nov 17 07:00:18 UTC 2026 <3 from Aetheriszk
Wed Nov 18 06:24:43 UTC 2026 <3 from Aetheriszk
Thu Nov 19 06:26:20 UTC 2026 <3 from Aetheriszk
Fri Nov 20 06:12:08 UTC 2026 <3 from Aetheriszk
Mon Nov 23 06:21:45 UTC 2026 <3 from Aetheriszk
Tue Nov 24 08:54:44 UTC 2026 <3 from Aetheriszk
Wed Nov 25 07:30:39 UTC 2026 <3 from Aetheriszk
Thu Nov 26 07:19:43 UTC 2026 <3 from Aetheriszk
Fri Nov 27 07:16:27 UTC 2026 <3 from Aetheriszk
Mon Nov 30 06:51:24 UTC 2026 <3 from Aetheriszk
Tue Dec  1 14:53:42 UTC 2026 <3 from Aetheriszk
Wed Dec  2 20:36:18 UTC 2026 <3 from Aetheriszk
Fri Dec  4 00:11:44 UTC 2026 <3 from Aetheriszk
Mon Dec  7 06:51:22 UTC 2026 <3 from Aetheriszk
Tue Dec  8 10:11:25 UTC 2026 <3 from Aetheriszk
Wed Dec  9 10:12:17 UTC 2026 <3 from Aetheriszk
Thu Dec 10 13:32:14 UTC 2026 <3 from Aetheriszk
Fri Dec 11 14:03:08 UTC 2026 <3 from Aetheriszk
Mon Dec 14 12:59:17 UTC 2026 <3 from Aetheriszk
Tue Dec 15 18:48:35 UTC 2026 <3 from Aetheriszk
Wed Dec 16 11:17:18 UTC 2026 <3 from Aetheriszk
Thu Dec 17 04:59:35 UTC 2026 <3 from Aetheriszk
Fri Dec 18 04:25:29 UTC 2026 <3 from Aetheriszk
Mon Dec 21 04:33:01 UTC 2026 <3 from Aetheriszk
Tue Dec 22 05:53:25 UTC 2026 <3 from Aetheriszk
Wed Dec 23 05:10:57 UTC 2026 <3 from Aetheriszk
Thu Dec 24 05:17:12 UTC 2026 <3 from Aetheriszk
Fri Dec 25 04:59:46 UTC 2026 <3 from Aetheriszk
Mon Dec 28 05:13:49 UTC 2026 <3 from Aetheriszk
Tue Dec 29 06:19:00 UTC 2026 <3 from Aetheriszk
Wed Dec 30 05:26:09 UTC 2026 <3 from Aetheriszk
Thu Dec 31 05:28:23 UTC 2026 <3 from Aetheriszk
Fri Jan  1 05:48:54 UTC 2027 <3 from Aetheriszk

+++
title = 'Privacy Policy — shorts-bot'
draft = false
url = '/shorts-privacy/'
ShowReadingTime = false
ShowToc = false
ShowBreadCrumbs = false
[sitemap]
  disable = true
+++

Last updated: 2026-12-02

shorts-bot is a private automation tool operated by a single individual to upload videos to YouTube channels owned by that same individual. It is not offered to the public.

## Data accessed

- The tool uses the YouTube Data API with two scopes: `youtube.upload`, to upload videos to the operator's own channels, and `youtube.readonly`, only to confirm the authorized channel is the operator's own before uploading.
- It does not read, collect, or store any personal data of YouTube users or viewers.
- OAuth tokens are stored only as encrypted secrets in the operator's private repository and are never shared with third parties.

## Data retention and deletion

- No personal data of YouTube users or viewers is collected, so there is nothing to delete for them.
- The only stored data are logs of the operator's own uploads (video ID, title, upload time) in the operator's private repository. The operator can delete them at any time.
- Revoking access at https://myaccount.google.com/permissions immediately invalidates the stored OAuth token; the operator then deletes the token from the repository secrets.

## Use of YouTube API Services

This tool uses YouTube API Services. By using it you are also subject to the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy).
Access can be revoked at any time at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions).

Terms of Service: [https://park-q.github.io/shorts-terms/](https://park-q.github.io/shorts-terms/)

## Contact

boyeon3893@gmail.com

---

## 개인정보처리방침 — shorts-bot

shorts-bot은 운영자 1인이 본인 소유의 YouTube 채널에 영상을 업로드하기 위해 사용하는 비공개 자동화 도구이며, 일반에 제공되지 않습니다.

- YouTube Data API의 `youtube.upload`(본인 채널 업로드)와 `youtube.readonly`(업로드 전 본인 채널인지 확인) 권한만 사용합니다.
- YouTube 사용자나 시청자의 개인정보를 읽거나 수집·저장하지 않습니다.
- OAuth 토큰은 운영자의 비공개 저장소에 암호화된 Secret으로만 보관하며 제3자와 공유하지 않습니다.
- YouTube API 서비스를 사용하므로 [YouTube 서비스 약관](https://www.youtube.com/t/terms)과 [Google 개인정보처리방침](https://policies.google.com/privacy)이 함께 적용됩니다.
- 보관하는 데이터는 운영자 본인 업로드 기록(영상 ID, 제목, 업로드 시각)뿐이며 운영자가 언제든 삭제할 수 있습니다. 권한을 철회하면 저장된 OAuth 토큰은 즉시 무효화되고, 운영자는 저장소 Secret에서 토큰을 삭제합니다.
- 권한은 [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions) 에서 언제든 철회할 수 있습니다.

연락처: boyeon3893@gmail.com

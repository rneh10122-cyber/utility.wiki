<!-- ==================== Custom Footer ==================== -->
<footer class="footer">
  <div class="footer-inner">

    <div class="footer-brand">
      <span class="footer-title">HOT-PLACE Utility Center</span>
      <p class="footer-desc">
        빠르고 안전한 공식 다운로드 링크만 제공합니다.
      </p>
    </div>

    <div class="footer-links">
      <a href="https://all.hot-place.co.kr">메인 사이트</a>
      <a href="https://calendar.hot-place.co.kr">여행 일정 도구</a>
      <a href="https://hot-place.co.kr">핫플레이스 홈</a>
    </div>

    <div class="footer-copy">
      © 2025 HOT-PLACE. All Rights Reserved.
    </div>

  </div>
</footer>

<style>
  .footer {
    margin-top: 40px;
    padding: 28px 16px;
    background: rgba(255, 255, 255, 0.65);
    backdrop-filter: blur(12px);
    border-top: 1px solid rgba(0,0,0,0.06);
  }

  .footer-inner {
    max-width: 620px;
    margin: 0 auto;
    text-align: center;
    font-family: 'Pretendard', sans-serif;
  }

  .footer-title {
    font-size: 16px;
    font-weight: 700;
    color: #2a2e39;
  }

  .footer-desc {
    font-size: 13px;
    margin: 4px 0 12px;
    color: #555;
  }

  .footer-links {
    margin: 10px 0 14px;
    display: flex;
    justify-content: center;
    gap: 18px;
    flex-wrap: wrap;
  }

  .footer-links a {
    font-size: 13px;
    text-decoration: none;
    color: #3a4eff;
    font-weight: 600;
  }

  .footer-links a:hover {
    text-decoration: underline;
  }

  .footer-copy {
    font-size: 12px;
    color: #777;
    margin-top: 12px;
  }

  /* 다크모드 자동 대응 */
  @media (prefers-color-scheme: dark) {
    .footer {
      background: rgba(30, 30, 36, 0.55);
      color: #eee;
      border-top: 1px solid rgba(255,255,255,0.08);
    }

    .footer-title { color: #fff; }
    .footer-desc { color: #ccc; }
    .footer-links a { color: #7d9dff; }
    .footer-copy { color: #999; }
  }
</style>

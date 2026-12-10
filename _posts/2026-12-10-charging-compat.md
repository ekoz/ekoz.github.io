---
layout: post
title: 充电器混用速查：三种组合，实际会怎样
author: eko.zhan
categories: Summary
tags: charger
custom_css: /assets/css/charging-compat.css
banner:
  image: ./assets/images/banners/banner-1.jpg
  opacity: 0.8
---

<article class="cc">
  <p class="cc-lede">小米 15（5400mAh，90W 私有协议）与 67W 笔记本之间的充电器互插。先看口型，再看功率。</p>
  <div class="cc-verdict">
    <svg class="cc-bolt" viewBox="0 0 24 24" aria-hidden="true"><path d="M13 2 4 14h6l-1 8 9-12h-6l1-8Z"/></svg>
    <p><strong>只要插得上、协议对得上，就是安全的。</strong>大功率充电器不会「灌坏」设备，小功率充电器也不会伤电池。真正有风险的是充电器质量，不是瓦数。<em>唯一实质代价是速度。</em></p>
  </div>
  <section class="cc-block">
    <div class="cc-heading">
      <h2>三种组合</h2>
      <span class="cc-index">01</span>
    </div>
    <div class="cc-cards">
      <article class="cc-card">
        <div class="cc-pair">
          <span class="cc-chip"><span>普通慢充头</span><b>5V / 2A</b></span>
          <svg class="cc-arrow" viewBox="0 0 20 20" aria-hidden="true"><path d="M3 10h12M11 5l5 5-5 5"/></svg>
          <span class="cc-chip cc-chip--target">小米 15</span>
        </div>
        <div class="cc-meter" aria-hidden="true">
          <div class="cc-meter__track"><span class="cc-meter__range" style="--from:5.6%;--to:11.1%"></span></div>
          <div class="cc-meter__scale"><span>0</span><span>原装 90 W</span></div>
        </div>
        <dl class="cc-specs">
          <div class="cc-spec"><dt>结论</dt><dd><span class="cc-ok">可以充，不伤电池</span></dd></div>
          <div class="cc-spec"><dt>实际功率</dt><dd><span class="cc-num">5 – 10 W</span></dd></div>
          <div class="cc-spec"><dt>充满耗时</dt><dd><span class="cc-num">3 – 4.5 h</span>（原装 90W 约 40 分钟）</dd></div>
          <div class="cc-spec"><dt>风险</dt><dd>无</dd></div>
        </dl>
        <p class="cc-note">低功率充电温升小，对电池循环寿命中性偏好。老式 USB-A 口头配 A-to-C 线，可能只协商到 5V / 1A。</p>
      </article>

      <article class="cc-card">
        <div class="cc-pair">
          <span class="cc-chip"><span>小米 90W 充电头</span><b>C 口</b></span>
          <svg class="cc-arrow" viewBox="0 0 20 20" aria-hidden="true"><path d="M3 10h12M11 5l5 5-5 5"/></svg>
          <span class="cc-chip cc-chip--target">67W 笔记本</span>
        </div>
        <div class="cc-meter" aria-hidden="true">
          <div class="cc-meter__track"><span class="cc-meter__range" style="--from:94%;--to:98.5%"></span></div>
          <div class="cc-meter__scale"><span>0</span><span>笔记本 67 W</span></div>
        </div>
        <dl class="cc-specs">
          <div class="cc-spec"><dt>结论</dt><dd><span class="cc-ok">C 口可用</span> · <span class="cc-warn">A 口基本不行</span></dd></div>
          <div class="cc-spec"><dt>实际功率</dt><dd><span class="cc-num">65 W</span>（20V / 3.25A）</dd></div>
          <div class="cc-spec"><dt>前提</dt><dd>充电头是 USB-C 输出，且笔记本 C 口支持充电</dd></div>
          <div class="cc-spec"><dt>风险</dt><dd>无</dd></div>
        </dl>
        <p class="cc-note">90W 是小米私有协议，只有小米手机吃得到；走标准 PD 时上限 65W，对 67W 的本几乎等同原装。USB-A 口头没有 PD，接笔记本多半只给 5V 慢补甚至不认。</p>
      </article>

      <article class="cc-card">
        <div class="cc-pair">
          <span class="cc-chip"><span>笔记本 PD 充电器</span><b>USB-C</b></span>
          <svg class="cc-arrow" viewBox="0 0 20 20" aria-hidden="true"><path d="M3 10h12M11 5l5 5-5 5"/></svg>
          <span class="cc-chip cc-chip--target">小米 15</span>
        </div>
        <div class="cc-meter" aria-hidden="true">
          <div class="cc-meter__track"><span class="cc-meter__range" style="--from:20%;--to:33.3%"></span></div>
          <div class="cc-meter__scale"><span>0</span><span>原装 90 W</span></div>
        </div>
        <dl class="cc-specs">
          <div class="cc-spec"><dt>结论</dt><dd><span class="cc-ok">可以充，到不了 90W</span></dd></div>
          <div class="cc-spec"><dt>实际功率</dt><dd><span class="cc-num">18 – 30 W</span>（支持 PPS 才有 30W）</dd></div>
          <div class="cc-spec"><dt>风险</dt><dd>无</dd></div>
        </dl>
        <p class="cc-note">瓶颈在手机。100W、140W 的笔记本头充小米 15，速度与 65W 头没有区别。老款圆口 DC 充电器不是 PD 协议，不能直接充手机。</p>
      </article>

    </div>
  </section>

  <section class="cc-block">
    <div class="cc-heading">
      <h2>为什么功率过大不危险</h2>
      <span class="cc-index">02</span>
    </div>
    <ol class="cc-steps">
      <li class="cc-step">
        <span class="cc-step__n">01 / 广播</span>
        <h3>充电器先自报家门</h3>
        <p>接上后先报出自己支持哪些电压电流档，比如 5V / 9V / 15V / 20V。</p>
      </li>
      <li class="cc-step">
        <span class="cc-step__n">02 / 挑选</span>
        <h3>设备自己挑一档</h3>
        <p>设备从这份清单里挑一档，再回给充电器。取多少由设备决定。</p>
      </li>
      <li class="cc-step">
        <span class="cc-step__n">03 / 兜底</span>
        <h3>谈不拢就退回 5V</h3>
        <p>这就是第三方头充小米 15 只有十几瓦的原因。</p>
      </li>
    </ol>
  </section>

  <section class="cc-block">
    <div class="cc-heading">
      <h2>不是风险 vs 真风险</h2>
      <span class="cc-index">03</span>
    </div>
    <div class="cc-panels">
      <section class="cc-panel cc-panel--safe">
        <h3>常见误解，其实没问题</h3>
        <ul>
          <li>充电器功率大于设备需求</li>
          <li>不同品牌的正规充电器混用</li>
          <li>边充边用（可能边充边掉，但不损电池）</li>
          <li>充电器摸起来比手机原装头热</li>
        </ul>
      </section>
      <section class="cc-panel cc-panel--risk">
        <h3>真正伤设备的情况</h3>
        <ul>
          <li>杂牌、老化、来路不明的充电器</li>
          <li>线材破损、接口松动打火</li>
          <li>高温环境充电（被子里、太阳直射）</li>
          <li>长期停留在 100% 满电并持续插着</li>
        </ul>
      </section>
    </div>
  </section>

  <section class="cc-block">
    <div class="cc-heading">
      <h2>怎么确认实际功率</h2>
      <span class="cc-index">04</span>
    </div>
    <p class="cc-prose">插上后看系统提示。Windows 在电池图标上悬停可见「正在充电」和预估时间；显示 <b class="cc-num">60W</b> 或 <b class="cc-num">65W</b>，即表示 PD 协商成功。</p>
    <div class="cc-tools">
      <div class="cc-tool"><b>Windows</b>悬停电池图标，或装 BatteryInfoView 直接读输入功率。</div>
      <div class="cc-tool"><b>Android</b>用 AccuBattery 一类工具观察充电电流。</div>
    </div>
  </section>

  <footer class="cc-closing">
    <p>出门只带一个 65W 以上、C 口输出的 PD 充电头，手机和笔记本都能应急，是最省事的做法。</p>
  </footer>
</article>

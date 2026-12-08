```aura width=860 height=260
<div style={{ display: 'flex', width: '100%', height: '100%', backgroundColor: '#0D1117', border: '1px solid #30363D', borderRadius: 12, position: 'relative', overflow: 'hidden', fontFamily: 'Inter' }}>
  <style>{`
    @keyframes trace { 0%, 100% { opacity: 0.35; } 50% { opacity: 1; } }
    #trace { animation: trace 5s ease-in-out infinite; }
    @media (prefers-reduced-motion: reduce) { #trace { animation: none; } }
  `}</style>
  <svg width="860" height="260" style={{ position: 'absolute', top: 0, left: 0 }}>
    <path d="M 590 0 V 260 M 650 0 V 260 M 710 0 V 260 M 770 0 V 260 M 830 0 V 260 M 560 40 H 860 M 560 100 H 860 M 560 160 H 860 M 560 220 H 860" stroke="#252B32" strokeWidth="1" />
    <path d="M 596 190 L 657 190 L 692 151 L 739 151 L 781 96 L 826 96" fill="none" stroke="#9D2731" strokeWidth="2" />
    <circle id="trace" cx="781" cy="96" r="4" fill="#FF4545" />
    <path d="M 32 32 H 80" stroke="#FF4545" strokeWidth="3" />
  </svg>
  <div style={{ display: 'flex', flexDirection: 'column', padding: '52px 40px 36px', width: '590px' }}>
    <div style={{ color: '#FF6666', fontSize: 13, fontWeight: 700, letterSpacing: 3 }}>TECHNICAL EXPERTISE</div>
    <div style={{ color: '#E6EDF3', fontSize: 32, fontWeight: 700, marginTop: 16 }}>Building with purpose.</div>
    <div style={{ color: '#AEB8C2', fontSize: 17, marginTop: 14 }}>MERN stack · Data structures &amp; algorithms</div>
    <div style={{ color: '#8B949E', fontSize: 14, marginTop: 26 }}>React / Node.js / Express / MongoDB</div>
  </div>
</div>
```

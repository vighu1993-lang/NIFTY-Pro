NIFTY Pro – Starter PWA

આ પ્રારંભિક Safari Web App છે. તેમાં TradingViewનું embedded chart NSE:NIFTY માટે સેટ છે.

મહત્વપૂર્ણ:
- Chart internet સાથે જ load થાય છે.
- TradingView Widgetનું data delay, availability અને feature-set TradingView તથા exchange permissions પર આધારિત છે.
- આ prototype સ્વતંત્ર Live quote API નથી.
- App હાલમાં order place કરતી નથી.
- TradingView widgetની અંદર ઉપલબ્ધ chart tools/widgets પર આધારિત સુવિધાઓ જ કામ કરશે.
- PWA install કરવા HTTPS hosting જરૂરી છે; ફક્ત ZIP ખોલવાથી Home Screen App બનશે નહીં.

Deploy:
1. ZIP extract કરો.
2. બધા files કોઈ HTTPS static hosting પર upload કરો (જેમ કે GitHub Pages).
3. iPhone Safariમાં તમારી HTTPS URL ખોલો.
4. Share → Add to Home Screen → Add.

આગળના વિકાસમાં native-like chart controls, custom indicators, strategy/backtest engine અને alerts ઉમેરવાના રહેશે. Embedded TradingView chartની આંતરિક candle dataને સીધું વાંચી શકાતું નથી; custom strategy/backtesting માટે અલગથી અધિકૃત historical data source જરૂરી રહેશે.

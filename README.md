# smart-scalper-pro-india
TradingView Pine Script v6 confluence scalping strategy for NSE
// ═══════════════════════════════════════════════════════════════════════════
// ⚠️ DISCLAIMER: This script is for EDUCATIONAL and LEARNING purposes only.
// It does NOT guarantee profits. Past performance in backtests does NOT
// guarantee future results. Trading involves substantial risk of loss.
// The author is not a SEBI-registered advisor. Always do your own research
// and consult a qualified financial advisor before trading with real money.
// Use paper trading / simulation mode first.
// ═══════════════════════════════════════════════════════════════════════════
//
// BEST INSTRUMENTS TO USE THIS ON:
//   - NSE:BANKNIFTY (Bank Nifty Futures) — most liquid for 1-min scalping
//   - NSE:NIFTY (Nifty 50 Futures)
//   - NSE:RELIANCE, NSE:HDFCBANK, NSE:ICICIBANK, NSE:TCS — liquid large-caps
//   - Timeframe: 1 minute (primary), 5 minute (secondary/confirmation)
//
// NOTE ON INDICATOR vs STRATEGY MODE:
//   Pine Script requires the declaration statement (indicator() or
//   strategy()) to be fixed at compile time — a single script cannot switch
//   between the two declaration types at runtime. This script is declared
//   as a strategy(), which gives you BOTH worlds: it plots all signals,
//   overlays, and the dashboard exactly like an indicator, AND it powers
//   the Strategy Tester for backtesting. Use the "Enable Strategy Orders"
//   toggle below to turn actual order execution on/off — when off, the
//   script behaves like a pure signal indicator (no trades logged).
// ═══════════════════════════════════════════════════════════════════════════

//@version=6
strategy(title="Smart Scalper Pro — Indian Markets", shorttitle="SSP-India",
     overlay=true, initial_capital=100000, currency=currency.INR,
     default_qty_type=strategy.fixed, default_qty_value=1,
     commission_type=strategy.commission.percent, commission_value=0.03,
     slippage=2, pyramiding=0, calc_on_every_tick=false,
     max_lines_count=50, max_labels_count=200)

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 7 — USER INPUT PANEL
// ═══════════════════════════════════════════════════════════════════════════

// ── 📊 Strategy Settings ─────────────────────────────────────────────────
grpStrat = "📊 Strategy Settings"
enableTrading   = input.bool(true, "Enable Strategy Orders (backtest execution)", group=grpStrat, tooltip="Turn OFF to use this purely as a signal indicator with no simulated trades.")
minConfluence   = input.int(4, "Minimum Confluence Score", minval=1, maxval=6, group=grpStrat)
useEMA          = input.bool(true, "Enable EMA Crossover Module", group=grpStrat)
useVWAP         = input.bool(true, "Enable VWAP Filter Module", group=grpStrat)
useRSI          = input.bool(true, "Enable RSI Filter Module", group=grpStrat)
useMACD         = input.bool(true, "Enable MACD Module", group=grpStrat)
useSupertrend   = input.bool(true, "Enable Supertrend Module", group=grpStrat)
useVolume       = input.bool(true, "Enable Volume Confirmation Module", group=grpStrat)

// ── 📈 EMA Settings ──────────────────────────────────────────────────────
grpEMA = "📈 EMA Settings"
emaFastLen = input.int(9, "Fast EMA Period", minval=1, group=grpEMA)
emaSlowLen = input.int(21, "Slow EMA Period", minval=1, group=grpEMA)

// ── 🔵 VWAP Settings ─────────────────────────────────────────────────────
grpVWAP = "🔵 VWAP Settings"
vwapEnabled = input.bool(true, "Enable VWAP Filter", group=grpVWAP)

// ── 📉 RSI Settings ──────────────────────────────────────────────────────
grpRSI = "📉 RSI Settings"
rsiLen       = input.int(14, "RSI Period", minval=1, group=grpRSI)
rsiBuyLower  = input.float(30, "RSI Buy Lower Bound", group=grpRSI)
rsiBuyUpper  = input.float(65, "RSI Buy Upper Bound", group=grpRSI)
rsiSellLower = input.float(35, "RSI Sell Lower Bound", group=grpRSI)
rsiSellUpper = input.float(70, "RSI Sell Upper Bound", group=grpRSI)

// ── 🔀 MACD Settings ─────────────────────────────────────────────────────
grpMACD = "🔀 MACD Settings"
macdFastLen   = input.int(12, "MACD Fast Length", group=grpMACD)
macdSlowLen   = input.int(26, "MACD Slow Length", group=grpMACD)
macdSignalLen = input.int(9, "MACD Signal Length", group=grpMACD)

// ── 🔺 Supertrend Settings ───────────────────────────────────────────────
grpST = "🔺 Supertrend Settings"
stATRLen = input.int(10, "Supertrend ATR Period", minval=1, group=grpST)
stMult   = input.float(3.0, "Supertrend Multiplier", minval=0.1, step=0.1, group=grpST)

// ── 🔊 Volume Settings ───────────────────────────────────────────────────
grpVol = "🔊 Volume Settings"
volMALen        = input.int(20, "Volume MA Period", minval=1, group=grpVol)
volMultiplier   = input.float(1.2, "Volume Multiplier Threshold", minval=0.1, step=0.1, group=grpVol)

// ── 🎯 Risk Management ───────────────────────────────────────────────────
grpRisk = "🎯 Risk Management"
riskAtrLen      = input.int(14, "Risk ATR Length", minval=1, group=grpRisk)
slAtrMult       = input.float(1.5, "SL ATR Multiplier", minval=0.1, step=0.1, group=grpRisk)
tp1AtrMult      = input.float(1.5, "Target 1 ATR Multiplier", minval=0.1, step=0.1, group=grpRisk)
tp2AtrMult      = input.float(2.5, "Target 2 ATR Multiplier", minval=0.1, step=0.1, group=grpRisk)
enableTarget2   = input.bool(true, "Enable Target 2 (full exit)", group=grpRisk)
useTrailingSL   = input.bool(true, "Enable Trailing SL", group=grpRisk)
trailAtrMult    = input.float(1.0, "Trailing SL ATR Multiplier", minval=0.1, step=0.1, group=grpRisk)
riskPercent     = input.float(2.0, "Risk Per Trade (%)", minval=0.1, step=0.1, group=grpRisk)
useAutoSizing   = input.bool(true, "Use Auto Position Sizing (risk-based)", group=grpRisk)
fixedQty        = input.int(1, "Fixed Quantity / Lot Size (if auto sizing OFF)", minval=1, group=grpRisk)
reverseOnOpposite = input.bool(true, "Reverse Position On Opposite Signal", group=grpRisk)

// ── ⏰ Session Settings ──────────────────────────────────────────────────
grpSession = "⏰ Session Settings"
marketOpenHour    = input.int(9, "Market Open Hour (IST)", minval=0, maxval=23, group=grpSession)
marketOpenMinute  = input.int(15, "Market Open Minute (IST)", minval=0, maxval=59, group=grpSession)
marketCloseHour   = input.int(15, "Market Close Hour (IST)", minval=0, maxval=23, group=grpSession)
marketCloseMinute = input.int(30, "Market Close Minute (IST)", minval=0, maxval=59, group=grpSession)
skipFirstMinutes  = input.int(5, "Skip First N Minutes After Open", minval=0, group=grpSession)
lastEntryHour     = input.int(15, "Last Entry Hour (IST)", minval=0, maxval=23, group=grpSession)
lastEntryMinute   = input.int(15, "Last Entry Minute (IST)", minval=0, maxval=59, group=grpSession)
forceCloseHour    = input.int(15, "Force Close Hour (IST)", minval=0, maxval=23, group=grpSession)
forceCloseMinute  = input.int(20, "Force Close Minute (IST)", minval=0, maxval=59, group=grpSession)

// ── 🎨 Display Settings ──────────────────────────────────────────────────
grpDisp = "🎨 Display Settings"
showDashboard  = input.bool(true, "Show Dashboard Table", group=grpDisp)
showSLTPLines  = input.bool(true, "Show SL/Target Lines", group=grpDisp)
showLabels     = input.bool(true, "Show Signal Labels & Arrows", group=grpDisp)
showBgColor    = input.bool(true, "Background Trade Coloring", group=grpDisp)

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 3 — INDIAN MARKET SESSION FILTERS
// ═══════════════════════════════════════════════════════════════════════════

istHour   = hour(time, "Asia/Kolkata")
istMinute = minute(time, "Asia/Kolkata")
currentMinutesIST = istHour * 60 + istMinute

marketOpenMinutesOfDay  = marketOpenHour * 60 + marketOpenMinute
marketCloseMinutesOfDay = marketCloseHour * 60 + marketCloseMinute
tradingStartMinutes     = marketOpenMinutesOfDay + skipFirstMinutes
lastEntryMinutesOfDay   = lastEntryHour * 60 + lastEntryMinute
forceCloseMinutesOfDay  = forceCloseHour * 60 + forceCloseMinute

inMarketHours = currentMinutesIST >= marketOpenMinutesOfDay and currentMinutesIST <= marketCloseMinutesOfDay
inSafeWindow  = currentMinutesIST >= tradingStartMinutes and currentMinutesIST <= lastEntryMinutesOfDay
forceExitTime = currentMinutesIST >= forceCloseMinutesOfDay and currentMinutesIST <= marketCloseMinutesOfDay

bgcolor(showBgColor and inSafeWindow and strategy.position_size == 0 ? color.new(color.green, 96) : na, title="Safe Trading Window")
bgcolor(showBgColor and not inMarketHours ? color.new(color.gray, 95) : na, title="Outside Market Hours")

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 1 — CORE STRATEGY LOGIC (Multi-Confirmation System)
// ═══════════════════════════════════════════════════════════════════════════

// 1. EMA Crossover
emaFastVal = ta.ema(close, emaFastLen)
emaSlowVal = ta.ema(close, emaSlowLen)
emaBuy = emaFastVal > emaSlowVal
emaSell = emaFastVal < emaSlowVal

// 2. VWAP Filter (session VWAP resets automatically each new day)
vwapVal = ta.vwap(hlc3)
vwapBuy = close > vwapVal
vwapSell = close < vwapVal

// 3. RSI Filter
rsiVal = ta.rsi(close, rsiLen)
rsiBuy = rsiVal > rsiBuyLower and rsiVal < rsiBuyUpper
rsiSell = rsiVal > rsiSellLower and rsiVal < rsiSellUpper

// 4. MACD Confirmation
[macdLine, macdSignalLine, macdHist] = ta.macd(close, macdFastLen, macdSlowLen, macdSignalLen)
macdBuy = macdHist > 0 and macdHist > macdHist[1]
macdSell = macdHist < 0 and macdHist < macdHist[1]

// 5. Supertrend
[stVal, stDir] = ta.supertrend(stMult, stATRLen)
stBuy = stDir < 0
stSell = stDir > 0

// 6. Volume Confirmation (gate, contributes to whichever side is forming)
volMA = ta.sma(volume, volMALen)
volOk = volMA > 0 and volume > volMA * volMultiplier

// Confluence Scoring
buyScore  = (useEMA and emaBuy ? 1 : 0) + (useVWAP and vwapEnabled and vwapBuy ? 1 : 0) + (useRSI and rsiBuy ? 1 : 0) + (useMACD and macdBuy ? 1 : 0) + (useSupertrend and stBuy ? 1 : 0) + (useVolume and volOk ? 1 : 0)
sellScore = (useEMA and emaSell ? 1 : 0) + (useVWAP and vwapEnabled and vwapSell ? 1 : 0) + (useRSI and rsiSell ? 1 : 0) + (useMACD and macdSell ? 1 : 0) + (useSupertrend and stSell ? 1 : 0) + (useVolume and volOk ? 1 : 0)

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 2 — ENTRY & EXIT RULES
// ═══════════════════════════════════════════════════════════════════════════

riskATR = ta.atr(riskAtrLen)

exitLongOnOpposite  = strategy.position_size > 0 and sellScore >= minConfluence
exitShortOnOpposite = strategy.position_size < 0 and buyScore >= minConfluence

skipLongEntry = false
skipShortEntry = false

if exitLongOnOpposite and not reverseOnOpposite
    strategy.close("Long", comment="Opposite Signal Exit")
    skipShortEntry := true

if exitShortOnOpposite and not reverseOnOpposite
    strategy.close("Short", comment="Opposite Signal Exit")
    skipLongEntry := true

longCondition  = enableTrading and inSafeWindow and buyScore >= minConfluence and buyScore > sellScore and strategy.position_size <= 0 and not skipLongEntry
shortCondition = enableTrading and inSafeWindow and sellScore >= minConfluence and sellScore > buyScore and strategy.position_size >= 0 and not skipShortEntry

// Position sizing (risk-based)
calcQty(riskPerShare) =>
    riskAmount = strategy.equity * (riskPercent / 100)
    riskPerShare > 0 ? math.max(math.floor(riskAmount / riskPerShare), 1) : fixedQty

var float entryPriceVar = na
var float slPriceVar = na
var float tp1PriceVar = na
var float tp2PriceVar = na
var string lastSideVar = ""

if longCondition
    entryPriceVar := close
    slPriceVar  := entryPriceVar - riskATR * slAtrMult
    tp1PriceVar := entryPriceVar + riskATR * tp1AtrMult
    tp2PriceVar := entryPriceVar + riskATR * tp2AtrMult
    riskPerShare = entryPriceVar - slPriceVar
    qty = useAutoSizing ? calcQty(riskPerShare) : fixedQty
    lastSideVar := "LONG"
    strategy.entry("Long", strategy.long, qty=qty)
    alert("🟢 BUY Signal | " + syminfo.ticker + " | Price: " + str.tostring(close) + " | Score: " + str.tostring(buyScore) + "/6 | SL: " + str.tostring(slPriceVar) + " | Target: " + str.tostring(tp2PriceVar), alert.freq_once_per_bar_close)

if shortCondition
    entryPriceVar := close
    slPriceVar  := entryPriceVar + riskATR * slAtrMult
    tp1PriceVar := entryPriceVar - riskATR * tp1AtrMult
    tp2PriceVar := entryPriceVar - riskATR * tp2AtrMult
    riskPerShare = slPriceVar - entryPriceVar
    qty = useAutoSizing ? calcQty(riskPerShare) : fixedQty
    lastSideVar := "SHORT"
    strategy.entry("Short", strategy.short, qty=qty)
    alert("🔴 SELL Signal | " + syminfo.ticker + " | Price: " + str.tostring(close) + " | Score: " + str.tostring(sellScore) + "/6 | SL: " + str.tostring(slPriceVar) + " | Target: " + str.tostring(tp2PriceVar), alert.freq_once_per_bar_close)

// Trailing stop parameters (activates after 1x ATR move in profit)
trailPriceLong  = useTrailingSL ? entryPriceVar + 1.0 * riskATR : na
trailOffsetLong = useTrailingSL ? (trailAtrMult * riskATR / syminfo.mintick) : na
trailPriceShort = useTrailingSL ? entryPriceVar - 1.0 * riskATR : na
trailOffsetShort = useTrailingSL ? (trailAtrMult * riskATR / syminfo.mintick) : na

if strategy.position_size > 0
    strategy.exit("Exit1-L", "Long", qty_percent=50, limit=tp1PriceVar, stop=slPriceVar, comment_profit="🎯 Target 1 Hit", comment_loss="🛑 SL Hit")
    if enableTarget2
        strategy.exit("Exit2-L", "Long", qty_percent=100, limit=tp2PriceVar, stop=slPriceVar, trail_price=trailPriceLong, trail_offset=trailOffsetLong, comment_profit="🎯 Target 2 Hit", comment_loss="🛑 SL Hit", comment_trailing="📈 Trailing Stop Triggered")
    else
        strategy.exit("Exit2-L", "Long", qty_percent=100, stop=slPriceVar, trail_price=trailPriceLong, trail_offset=trailOffsetLong, comment_loss="🛑 SL Hit", comment_trailing="📈 Trailing Stop Triggered")

if strategy.position_size < 0
    strategy.exit("Exit1-S", "Short", qty_percent=50, limit=tp1PriceVar, stop=slPriceVar, comment_profit="🎯 Target 1 Hit", comment_loss="🛑 SL Hit")
    if enableTarget2
        strategy.exit("Exit2-S", "Short", qty_percent=100, limit=tp2PriceVar, stop=slPriceVar, trail_price=trailPriceShort, trail_offset=trailOffsetShort, comment_profit="🎯 Target 2 Hit", comment_loss="🛑 SL Hit", comment_trailing="📈 Trailing Stop Triggered")
    else
        strategy.exit("Exit2-S", "Short", qty_percent=100, stop=slPriceVar, trail_price=trailPriceShort, trail_offset=trailOffsetShort, comment_loss="🛑 SL Hit", comment_trailing="📈 Trailing Stop Triggered")

// Time-based exit — force close before market close, no new entries near close
if forceExitTime and strategy.position_size != 0
    strategy.close_all(comment="⏰ Time Exit")

// Alert on closed-trade exit reasons (SL / Target / Trailing)
var int lastAlertedTradeCount = 0
if strategy.closedtrades > lastAlertedTradeCount
    lastAlertedTradeCount := strategy.closedtrades
    exitComment = strategy.closedtrades.exit_comment(strategy.closedtrades - 1)
    if exitComment != ""
        alert(exitComment + " | " + syminfo.ticker + " | Price: " + str.tostring(close), alert.freq_once_per_bar_close)

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 4 — VISUAL DISPLAY & CHART OVERLAYS
// ═══════════════════════════════════════════════════════════════════════════

// Indicator overlays
plot(useEMA ? emaFastVal : na, "Fast EMA", color=color.blue, linewidth=1)
plot(useEMA ? emaSlowVal : na, "Slow EMA", color=color.orange, linewidth=1)
plot(vwapEnabled ? vwapVal : na, "VWAP", color=color.purple, linewidth=2)
plot(useSupertrend ? stVal : na, "Supertrend", color=stDir < 0 ? color.green : color.red, linewidth=2, style=plot.style_linebr)

// RSI / MACD (non-overlay, separate visual scale — right-click a plot and
// choose "Move to New Pane" in TradingView if it renders squashed against price)
plot(useRSI ? rsiVal : na, "RSI", color=color.teal, display=display.pane)
hline(70, "RSI 70", color=color.new(color.gray, 60), display=display.pane)
hline(30, "RSI 30", color=color.new(color.gray, 60), display=display.pane)
plot(useMACD ? macdHist : na, "MACD Histogram", color=macdHist >= 0 ? color.lime : color.red, style=plot.style_columns, display=display.pane)

// Signal arrows (size scales with confluence strength)
plotshape(showLabels and longCondition and buyScore < 5, title="Buy (moderate)", style=shape.triangleup, location=location.belowbar, color=color.green, size=size.small)
plotshape(showLabels and longCondition and buyScore >= 5, title="Buy (strong)", style=shape.triangleup, location=location.belowbar, color=color.green, size=size.normal)
plotshape(showLabels and shortCondition and sellScore < 5, title="Sell (moderate)", style=shape.triangledown, location=location.abovebar, color=color.red, size=size.small)
plotshape(showLabels and shortCondition and sellScore >= 5, title="Sell (strong)", style=shape.triangledown, location=location.abovebar, color=color.red, size=size.normal)

// Signal labels with confluence score
if showLabels and longCondition
    label.new(bar_index, low, text="BUY ⬆ (" + str.tostring(buyScore) + "/6)", style=label.style_label_up, color=color.green, textcolor=color.white, size=size.small)
if showLabels and shortCondition
    label.new(bar_index, high, text="SELL ⬇ (" + str.tostring(sellScore) + "/6)", style=label.style_label_down, color=color.red, textcolor=color.white, size=size.small)

// SL / Target lines
var line entryLine = na
var line slLine = na
var line tp1Line = na
var line tp2Line = na

if showSLTPLines and (longCondition or shortCondition)
    if not na(entryLine)
        line.delete(entryLine)
    if not na(slLine)
        line.delete(slLine)
    if not na(tp1Line)
        line.delete(tp1Line)
    if not na(tp2Line)
        line.delete(tp2Line)
    entryLine := line.new(bar_index, entryPriceVar, bar_index + 30, entryPriceVar, color=color.blue, style=line.style_dashed, extend=extend.right, width=1)
    slLine    := line.new(bar_index, slPriceVar, bar_index + 30, slPriceVar, color=color.red, style=line.style_dashed, extend=extend.right, width=1)
    tp1Line   := line.new(bar_index, tp1PriceVar, bar_index + 30, tp1PriceVar, color=color.green, style=line.style_dashed, extend=extend.right, width=1)
    if enableTarget2
        tp2Line := line.new(bar_index, tp2PriceVar, bar_index + 30, tp2PriceVar, color=color.green, style=line.style_solid, extend=extend.right, width=2)

// Background trade coloring
bgColorLong  = color.new(color.green, 90)
bgColorShort = color.new(color.red, 90)
bgcolor(showBgColor and strategy.position_size > 0 ? bgColorLong : na, title="In Long Trade")
bgcolor(showBgColor and strategy.position_size < 0 ? bgColorShort : na, title="In Short Trade")

// Dashboard table (top-right)
var table dash = table.new(position.top_right, 2, 10, border_width=1, border_color=color.gray, frame_color=color.gray, frame_width=1)

var int todaySignalCount = 0
var int lastDayTracked = na
todayDay = dayofmonth(time, "Asia/Kolkata")
if todayDay != lastDayTracked
    lastDayTracked := todayDay
    todaySignalCount := 0
if longCondition or shortCondition
    todaySignalCount += 1

if showDashboard and barstate.islast
    currentSignalText = strategy.position_size > 0 ? "LONG" : strategy.position_size < 0 ? "SHORT" : "NO SIGNAL"
    sigColor = strategy.position_size > 0 ? color.green : strategy.position_size < 0 ? color.red : color.gray
    scoreText = strategy.position_size > 0 ? str.tostring(buyScore) + "/6" : strategy.position_size < 0 ? str.tostring(sellScore) + "/6" : str.tostring(math.max(buyScore, sellScore)) + "/6"
    winRate = strategy.closedtrades > 0 ? (strategy.wintrades / strategy.closedtrades) * 100 : 0.0
    openPnl = strategy.openprofit

    table.cell(dash, 0, 0, "Signal", text_color=color.white, bgcolor=color.new(color.navy, 0), text_size=size.small)
    table.cell(dash, 1, 0, currentSignalText, text_color=color.white, bgcolor=sigColor, text_size=size.small)
    table.cell(dash, 0, 1, "Confluence Score", text_color=color.black, bgcolor=color.new(color.gray, 70), text_size=size.small)
    table.cell(dash, 1, 1, scoreText, text_color=color.black, bgcolor=color.new(color.gray, 70), text_size=size.small)
    table.cell(dash, 0, 2, "EMA Cross", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 2, useEMA and (emaBuy or emaSell) ? (emaBuy ? "✅ Buy" : "✅ Sell") : "❌", text_size=size.small)
    table.cell(dash, 0, 3, "VWAP", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 3, useVWAP and vwapEnabled and (vwapBuy or vwapSell) ? (vwapBuy ? "✅ Buy" : "✅ Sell") : "❌", text_size=size.small)
    table.cell(dash, 0, 4, "RSI", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 4, useRSI and (rsiBuy or rsiSell) ? (rsiBuy ? "✅ Buy" : "✅ Sell") : "❌", text_size=size.small)
    table.cell(dash, 0, 5, "MACD", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 5, useMACD and (macdBuy or macdSell) ? (macdBuy ? "✅ Buy" : "✅ Sell") : "❌", text_size=size.small)
    table.cell(dash, 0, 6, "Supertrend", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 6, useSupertrend and (stBuy or stSell) ? (stBuy ? "✅ Buy" : "✅ Sell") : "❌", text_size=size.small)
    table.cell(dash, 0, 7, "Volume", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 7, useVolume and volOk ? "✅ OK" : "❌", text_size=size.small)
    table.cell(dash, 0, 8, "Open P&L / Win Rate", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 8, "₹" + str.tostring(openPnl, "#.##") + " / " + str.tostring(winRate, "#.#") + "%", text_size=size.small)
    table.cell(dash, 0, 9, "Signals Today", text_color=color.black, text_size=size.small)
    table.cell(dash, 1, 9, str.tostring(todaySignalCount), text_size=size.small)

// ═══════════════════════════════════════════════════════════════════════════
// SECTION 5 — ALERTS (static condition-dropdown alerts using placeholders)
// ═══════════════════════════════════════════════════════════════════════════

alertcondition(longCondition, title="BUY Signal", message="🟢 BUY Signal | {{ticker}} | Price: {{close}}")
alertcondition(shortCondition, title="SELL Signal", message="🔴 SELL Signal | {{ticker}} | Price: {{close}}")
alertcondition(strategy.position_size == 0 and strategy.position_size[1] != 0, title="Position Closed", message="Position Closed | {{ticker}} | Price: {{close}}")

// Note: for fully dynamic messages with live Score/SL/Target values, use
// "Create Alert" → Condition → "Any alert() function call" on this script,
// since alert() (used above in Section 2) carries the live values that
// alertcondition()'s static {{ }} placeholders cannot.

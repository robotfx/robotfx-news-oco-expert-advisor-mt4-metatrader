<div class="post-body post-content">
<div class="speech-bubble"><img alt="News EA Forex Expert Advisor" border="0" data-original-height="1280" data-original-width="1280" height="100" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiNvdwciNa7GbsHiSp8UZy00vUjL5zafjXqmZyQ3phY3OwFJ-cGIcBdJD8MR9UCftFYzb4e21jt0CWkYcyoiVfE0pEvEfetMnrDWt_16jfte7nZia4Lk1RNKVPrUfKM9ly2no6komroBZNUVgHy8nj7jgLTNASeZCLjLmqDtaqNVdrCi3VBi_mkhGrnsQ/s800-e365-rw/news-ea-min.webp" style="display: block;float: left;margin-right:5px" width="100"/> This <strong>News EA</strong> is a MetaTrader expert advisor designed for <em>forex news trading</em>. It uses a <strong>one-cancels-others (OCO)</strong> strategy to manage trades automatically and can <strong>trail winning positions</strong> to maximize profits during high-volatility news events.
</div><div style="text-align: center;"><h3><a href="#" id="Functions" name="Functions" title="News EA Functions">News (oco) main functions</a></h3></div><ul>
<li>Automatically places a defined number of <strong>opposite pending orders</strong> above (long) and below (short) the market price just before major <strong>forex news releases</strong></li>
<li>Deletes the opposite pending orders as soon as one order is triggered (<em>OCO – One Cancels Others</em>), ensuring precise news trade management</li>
<li>Supports <strong>stop-loss, take-profit, trailing stop, and break-even</strong> settings for effective risk management</li>
</ul>
<p>The <strong>News EA</strong> is designed specifically for <em>forex news trading</em> using an <strong>OCO (One Cancels Others)</strong> approach. This allows the EA to automatically close opposite pending orders once a triggered order becomes active, an essential feature for trading high-volatility news events.</p>
<p>Traders using the EA usually place a <strong>buy-stop</strong> and <strong>sell-stop</strong> pending order just before an important news release. During and immediately after the news, the price can move sharply in either direction, triggering one pending order and deleting the opposite one, minimizing risk while capturing potential profits.</p>
<div style="text-align: center;"><h3><a href="#" id="Examples" name="Examples" title="News EA Examples">Trade examples</a></h3></div><div id="examplesdiv"><table align="center" cellpadding="0" cellspacing="0" class="tr-caption-container">
<tbody>
<tr>
<td style="text-align: center;">
<img alt="How to trade forex news with RobotFX News EA on EURUSD chart" border="0" data-original-height="550" data-original-width="1280" height="274" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi5dDIXDPr4Oob9vrh3zpi42_duPFAuq14-HJjYWZret5BJIFs0c_EZ4VxV4E7Oz_AQlNxoNgbSNvMbwf3VT4hHLYi7GIUlNSz2ctVCixmXdEQ9dXpyBwsz-WcWz9SGi-FwSKUU4BSpqw8c/s0-e365-rw/news-expert-advisor.webp" title="RobotFX News Expert Advisor for MetaTrader trading news" width="640"/>
</td>
</tr>
<tr>
<td class="tr-caption">
<table align="center" cellpadding="0" cellspacing="0" class="tr-caption-container">
<tbody>
<tr>
<td class="tr-caption">OCO stands for <strong>One Cancels Others</strong> – when the price triggers one pending order, all opposite pending trades are automatically canceled.</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<p>The <strong>RobotFX News EA</strong> is different from other <strong>OCO expert advisors</strong> because it can place multiple pending orders at custom distances from each other, giving traders full control over their <strong>forex news trading strategy</strong>. It also includes essential features such as <strong>stop-loss, take-profit, break-even, and trailing stop</strong> for professional risk management.</p>
<p>As illustrated in the chart above, the EA placed three pending orders for both buys and sells. When the price hits the first pending order, the <strong>RobotFX News EA</strong> automatically cancels all remaining opposite pending orders, ensuring precise and efficient <strong>forex news trading execution</strong>.</p>
</div><div style="text-align: center;"><h3><a href="#" id="Settings" name="Settings" title="News EA Settings">News Settings</a></h3></div><div id="settings"><table align="center" cellpadding="0" cellspacing="0" class="tr-caption-container" style="margin-left: auto; margin-right: auto; text-align: center;"><tbody>
<tr><td style="text-align: center;"><img alt="News Expert Advisor settings" border="0" data-original-height="642" data-original-width="793" height="791" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh2NWZoEWshPDJ_aHHINwSCclRxJ4mI76sKwxG2npxcUJGC4pwtx8pW_L3rpEe2vOpKvdTv9CX1K0lg0eshP5IsIqNE4BLGhHxZsM_2tY3gVLD5-Oo5Z8zq8hF1AEMcBvsgYGwidOfy6rILia-zW6Cr7oWWJ4hPjFI5V__iI3jM3sT2suf8u8EByegD0w/s0-e365-rw/NEWS-EA-SETTINGS.webp" title="News Expert Advisor" width="640"/></td></tr>
<tr><td class="tr-caption" style="text-align: center;">OCO news allows the creation of more than 2 pending orders, just before forex news release</td></tr>
</tbody></table></div><ul><li>Enter your Client Email - fill this with your email IF you are using a paid version of this EA on a LIVE account</li>
<li>Change to news time - enter here the date/time when the news will happen (you can find this on numerous forex sites, such as ForexFactory or DailyFX)</li>
<li>Place pending orders (minutes before news) - enter the number of minutes before the news, when the EA will place the pending order(s); use decimals for seconds</li>
<li>Delete pending orders (minutes after news) - enter the number of minutes after the news release when the EA will start deleting the pending orders from the chart</li>
<li>Enable OCO (one cancels others) - set to true if you want the news EA to start deleting opposite pending orders as soon as the first pending order becomes active</li>
</ul><blockquote class="tr_bq">Example: if the price will hit a pending buy order, the EA will attempt to close the sell pending orders</blockquote><ul><li>Trades of each kind - set the number of pending sells and buys allowed by the EA to open</li>
<li>The distance between them (pips) - this is the distance between the trades of the same kind</li>
<li>Distance from current price (of first pending order) - the distance (at the forex news release time), where the EA will place the first opposite trades (ie 1st buy and 1st sell)</li>
<li>Stop-loss (in pips, from current price) is the distance where the EA will place the stoploss for the pending orders it opens</li>
<li>Take-profit (in pips, from first order) is the distance, in pips, where the EA will place the takeprofit, relative to the price level of the 1st order</li>
<li>TrailingStop/BreakEven - as soon as the price reaches this distance in pips, from a positive profit trade, the EA will place the stoploss at breakeven, and if the price will continue in the trader's favor, the SL will continue to move (ie trailing stop)</li>
<li>TrailingStep - the step (number of pips) the price has to move in favor of a positive trade for the EA to consider dragging the stoploss so it wil be place at the TrailingStop distance (above) away from the price at that moment</li>
<li>Slippage - applies to both placing the pending orders and trailing the price and it is measured in pips</li>
<li>MagicNumber - used to restrict the EA to monitor only trades with this number, in case the trader wants to open/manage other trades on a similar chart</li>
</ul><div style="text-align: center;"><h3><a href="https://www.youtube.com/playlist?list=PLc_lZWE-pgjv6yf6vrL-8m43bQiMCyTpU" id="Videos" name="Videos" rel="nofollow" title="News EA Videos">Watch how RobotFX News works</a></h3><br/></div><a name="more"></a>
<button onclick="hideshow()">Video Key Moments</button><div id="videocontent" style="display:none">
<p>- What is trading with the news? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=6&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="What is trading with the news">▶️</a></p>
<p>- How not to trade the forex news? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=87&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="How not to trade the forex news">▶️</a></p>
<p>- How to trade the forex news profitably? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=130&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="How to trade the forex news profitably">▶️</a></p>
<p>- Where to find the latest forex trading news? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=175&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="Where to find the latest trading news">▶️</a></p>
<p>- What economic news are best to trade? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=215&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="What news are best to trade">▶️</a></p>
<p>- Where to download a free News EA for MetaTrader? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=334&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="Where to download a free news expert advisor">▶️</a></p>
<p>- What are the News EA settings? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=426&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="What are the news EA settings">▶️</a></p>
<p>- What does OCO mean in forex trading? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=745&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="What does OCO mean">▶️</a></p>
<p>- What payment options are accepted for EA purchases? <a href="https://www.youtube.com/embed/xrOngm27kwk?start=972&amp;autoplay=1" rel="noopener noreferrer nofollow" target="youtubeframe" title="What payment options do you accept">▶️</a></p>
<button onclick="hideshow()">Close this menu</button>
</div>
<div class="youtube-lazy" data-si="gYCpOG4SrpVWH6nG" data-video-id="xrOngm27kwk" style="position:relative;width:100%;max-width:560px;height:315px;cursor:pointer;overflow:hidden;background:#000;">
<img alt="YouTube video thumbnail" loading="lazy" src="https://img.youtube.com/vi/xrOngm27kwk/hqdefault.jpg" style="width:100%;height:100%;object-fit:cover;display:block;border:0;"/>
<div style="position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-size:64px;color:white;text-shadow:0 0 10px black;">
    ▶
  </div>
</div>
<div style="background-color:#f8f8f8;border:1px solid #000;padding:10px 20px 0px 20px;">
<h4 style="font-weight:normal;">Download News EA free</h4>
<a href="https://drive.google.com/uc?export=download&amp;id=1xJG3npDK-cJtY-pz9giba0ApPGIgltvk" id="freedownload" name="freedownload" rel="noopener noreferrer nofollow" target="_blank" title="Free download">
<div style="width: 80%; margin: 0 auto; text-align: center; border: 1px solid #fff; border-radius: 4px; font-size: 1.2em; background-color: #444;color:#f0f0f0;padding:14px 20px;font-family: 'Roboto';display: -ms-flexbox; display: -webkit-flex; display: flex; -ms-flex-align: center; -webkit-align-items: center; -webkit-box-align: center; align-items: center;justify-content: center;"><svg height="24" style="margin-right:10px;" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M13 13v5.585l1.828-1.828 1.415 1.415L12 22.414l-4.243-4.242 1.415-1.415L11 18.585V13h2zM12 2a7.001 7.001 0 0 1 6.954 6.194 5.5 5.5 0 0 1-.953 10.784L18 17a6 6 0 0 0-11.996-.225L6 17v1.978a5.5 5.5 0 0 1-.954-10.784A7 7 0 0 1 12 2z" fill="rgba(240,240,240,1)"></path></svg> Download News EA - free version</div>
</a>
<em style="font-family: 'Roboto';color:#4e4e4e;font-size:0.8em"><svg height="12" viewbox="0 0 24 24" width="12" xmlns="http://www.w3.org/2000/svg"><path d="M0 0h24v24H0z" fill="none"></path><path d="M12 22C6.477 22 2 17.523 2 12S6.477 2 12 2s10 4.477 10 10-4.477 10-10 10zm0-2a8 8 0 1 0 0-16 8 8 0 0 0 0 16zm-1-5h2v2h-2v-2zm0-8h2v6h-2V7z" fill="rgba(220,20,60,1)"></path></svg>  Fully functional MetaTrader expert advisor, limited to demo accounts for risk-free testing
</em>
</div>
<span id="theprice">49</span>



</div>
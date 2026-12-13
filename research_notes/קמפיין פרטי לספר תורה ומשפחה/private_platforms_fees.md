# Israeli crowdfunding platforms for a PRIVATE FAMILY campaign (no עמותה), paid to the family: verified fees and terms

Research date: 2026-12-13. The scenario is a private family, with no nonprofit, raising ₪300–500k for a Torah scroll, Tehillim, other sefarim and general help for the family. Donors are mainly Israeli (ILS, Israeli cards, Bit), the family runs the page itself, and the goal is the lowest total fee.

**Evidence labels used throughout:**
- **[LIVE]**: read by me today on the platform's own live page (fetched with curl through the session proxy).
- **[LIVE-UI]**: a text string from the platform's live site code (its embedded translation dictionary), not a policy page.
- **[SNIPPET]**: taken only from a search-engine summary, not read on the page.
- **[PRIOR]**: from the earlier round's notes, also unverified.

**VAT:** 18% is used for all ₪ calculations (Israeli VAT rose from 17% to 18% on 1 Jan 2025 and is still 18% in 2026). [SNIPPET] — [Bizportal VAT calculator 2026](https://www.bizportal.co.il/additives/301/vat-calculator-2026-.html)

**Hosts I could not reach:** headstart.co.il (www.headstart.co.il returns a 302 redirect to it, and it is blocked), www.bitpay.co.il (Incapsula bot wall, 403), support.gofundme.com, torahclick.com, bpay.co.il and kolzchut (403). These hosts would need to be allowed in the session's network settings to be verified.

---

## 1. Which platforms let a private family raise money paid directly to the family, and on what terms?

### Takeaway
Only two platforms clearly offer a self-serve private or family campaign with payout to the family's own bank account and published fees: **IsraelGives/FundMe "private campaign"** and **Giveback (Headstart group)**. **Givechak** also accepts family and private campaigns, but its fee is not published. Its own showcase family campaign runs through a nonprofit, and its terms say it does not verify campaign managers.

The other options fail the requirements:
- **JGive:** nonprofits only.
- **GoFundMe:** Israel is not a supported country.
- **Bit and PayBox personal or group collection:** capped far below ₪300k.
- **TorahClick and Bpay:** could not be verified (hosts blocked).

### Cited Findings
- **IsraelGives FundMe has a "For yourself" track [LIVE].** "A private campaign lets you raise funds for yourself or your family. The funds are paid to your own bank account. Who can open one: private individuals in Israel. Currency: … (NIS) only. Tax receipts: none." — [IsraelGives help: FundMe private campaigns: fees and payouts](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **IsraelGives' four tracks [LIVE].** They are Tax-deductible (through the IsraelGives Foundation), For the IDF, For any charity, and "For yourself: a private campaign … the funds are paid to your own bank account." — [IsraelGives help: FundMe fundraising tracks](https://help.israeltoremet.org/en/articles/10130258-fundme-fundraising-tracks-which-campaign-should-i-create)
- **Giveback allows private individuals [LIVE-UI and LIVE]:**
  - The project-creation flow has the option "אני אדם פרטי" (UI key `entrepreneurPrivate`).
  - The site says: "עמותות, גופים או יזמים פרטיים, מטרה ענקית או קטנה וחשובה- לכל אחד ולכל מטרה יש מקום אצלנו."
  - The terms define the fundraiser as "יוצר הפרויקט ו/או הגוף המגייס ו/או העמותה המגייסת".
  - Sources: [giveback.co.il](https://giveback.co.il/), [giveback.co.il/entrepreneur](https://giveback.co.il/entrepreneur), [Giveback תנאי שימוש (updated 11.11.26)](https://giveback.co.il/page/takanon)
- **Giveback scope [LIVE].** The FAQ says projects are welcome "בכל תחומי היזמות החברתית והתמיכה לקהילה: סביבה, חברה, עמותות וארגונים, בריאות, הקמת משפחה, בעלי חיים וכל מטרה אחרת, בעלת ערך חברתי וקהילתי". It adds that a "project" must be finite, "יש לו התחלה ברורה וסוף מוגדר". — [Giveback FAQ](https://giveback.co.il/page/faq)
- **Example of a personal campaign live on Giveback today [LIVE].** A couple raising for surrogacy ("יוצאים למסע פונדקאות … וזקוקים לעזרתכם") appears in the homepage data. — [giveback.co.il](https://giveback.co.il/)
- **Givechak accepts families [LIVE].** "אפשר לעשות גיוס המונים לאדם פרטי או למשפחה? כן. בגיבצ'אק רצים גם קמפיינים למשפחות ולאנשים פרטיים, למשל לטיפול רפואי, להחלמה או לעזרה למשפחה. קבלה לסעיף 46 ניתנת רק כשהתרומה עוברת דרך עמותה מוכרת." — [givechak.co.il](https://givechak.co.il/)
- **Givechak's showcase family campaign runs through a nonprofit [LIVE].** "יחד מחזירים את איתן דוד הביתה" states: "התרומות מוכרות לצורכי מס, ועוברות דרך עמותת ׳בצלמו׳". — [givechak.co.il/eitan1](https://givechak.co.il/eitan1)
- **JGive is nonprofits only [LIVE].** "הפלטפורמה … מאפשרת תרומה לכלל העמותות בישראל אשר ברשותן אישור ניהול תקין … וכן אישור לפי סעיף 46". Its charity terms describe registration "כעמותה". — [JGive תנאי שימוש](https://www.jgive.com/solutions/terms-of-use), [JGive terms for charities](https://www.jgive.com/solutions/terms-of-use-for-charities)
- **GoFundMe [LIVE].** Its pricing page lists the countries where fundraisers can be created: US, Australia, Austria, Belgium, Canada, Denmark, Finland, France, Germany, Ireland, Italy, Luxembourg, Mexico, Netherlands, Norway, Portugal, Spain, Sweden, Switzerland and UK. Israel is not on the list. — [GoFundMe pricing](https://www.gofundme.com/pricing)

### Inferences
- For a family that wants the money in its own account without an amuta, the realistic shortlist is IsraelGives FundMe private, Giveback and (if a quote is obtained) Givechak.
- None of the three gives donors a Section 46 tax receipt on a private campaign.

### Gaps
- None of the platforms explicitly addresses a *multi-purpose* campaign (Torah scroll + sefarim + general family help). See Q2–Q4 for each platform's purpose rules.

---

## 2. IsraelGives / FundMe / Israel Toremet: are private campaigns discontinued or active? Exact fees and terms.

### Takeaway
**Resolved: private campaigns are active.** As of December 2026 the help centre (all relevant articles "Updated this week") and both homepages describe an active "For yourself" track. New pricing applies to campaigns opened from **1 December 2026**:
- 5% platform fee per donation, waived (0%) on any donation where the donor tips at least 5%.
- One-time KYC fee of ₪300.
- All fees plus VAT.
- Payout only after ₪5,000 has been raised and KYC is approved, on the 1st of the second month after the donation month.

A help-centre search for "discontinued" returns no articles. The earlier "discontinued" claim is not supported by the current live help centre. It may reflect an interim state before the 1 Dec 2026 change, but that cannot be verified.

### Cited Findings
- **Fees for new private campaigns [LIVE]:**
  - "Platform fee: 5% of each donation. When the donor leaves a tip of at least 5% of the donation, there is no fee on that donation (0%)."
  - "KYC fee: a one-time fee of NIS 300, charged from your hora'at keva when we approve your KYC form."
  - "Fees do not include VAT."
  - Source: [FundMe private campaigns: fees and payouts](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts); same in Hebrew: [קמפיין FundMe פרטי: עמלות והעברת כספים](https://help.israeltoremet.org/he/articles/15191575)
- **Homepage pricing [LIVE].** "Private campaigns (Israel, NIS only): 5%, or 0% with a donor tip … Payouts start once your campaign has raised ₪5,000, with a minimum of ₪500 per payout." It also says: "prices listed here do not include Israeli VAT. Chargeback and refund fees may apply. Private campaigns require a one-time identity verification (KYC) once they raise ₪5,000, for a fee of ₪300 + VAT." — [israelgives.org/fundme](https://israelgives.org/fundme), Hebrew: [israeltoremet.org/fundme](https://www.israeltoremet.org/fundme)
- **Internal inconsistency on the homepage [LIVE].** The pricing headline says "Israel's lowest fees. No platform fee." The next line says "Private campaigns pay 5% per donation, or 0% when the donor adds a tip." "No platform fee" therefore does not describe private campaigns. — [israelgives.org/fundme](https://israelgives.org/fundme)
- **Card processing [LIVE, ambiguous]:**
  - For new private campaigns the only percentage fee listed is the 5% platform fee. No separate card-processing fee is listed.
  - For the Foundation track the homepage says explicitly "Credit card fee included". It does not say this for private campaigns.
  - The pre-1-Dec-2026 private model listed "a 2.9% payment processing fee".
  - Source: [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts), [israelgives.org/fundme](https://israelgives.org/fundme)
- **Opening process [LIVE].** "Before the campaign can go live, connect your bank account and have it approved, and sign a hora'at keva (direct debit). Our team reviews every new private campaign. Your campaign goes live once we approve it." Also: "We reserve the right to remove or cancel campaigns at any time." — [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **KYC [LIVE].** After ₪5,000 is raised, the family fills a KYC form asking "how the funds will be used", personal details, a photo of a valid ID issued less than 10 years ago, a PEP declaration, and a signature. "If KYC is not completed within 180 days of the campaign's opening date, we may cancel the campaign." — [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **Payout timing [LIVE].** "First payout: only after your campaign has raised at least NIS 5,000 and your KYC is approved. Payout date: donations are paid on the 1st of the second month after the month they were made. For example, donations made in January are paid on 1 March. Minimum payout: NIS 500 per payout." — [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **Refund trigger [LIVE].** "If refunds on your campaign go over 10% of its donations, or over NIS 999, we stop payouts and review the campaign. We may also postpone a payout if our team classifies your campaign as high-risk." — [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **Keep-what-you-raise [LIVE].** "You always keep everything you raise, even if you don't reach your goal. The one exception is private campaigns, which must raise at least NIS 5,000 before any payout." — [FundMe: crowdfunding with no platform fee](https://help.israeltoremet.org/en/articles/4095021-fundme-crowdfunding-with-no-platform-fee)
- **Tips mechanics [LIVE]:**
  - "Credit card donations: the tip is charged as a separate transaction."
  - "Bit or PayPal donations: the tip is added to the donation amount. We deduct it when we pay out your funds."
  - "Tips are not counted in the campaign's total."
  - This also confirms that **credit card, Bit and PayPal** are accepted on private campaigns.
  - Source: [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **Grandfathered terms for campaigns opened before 1 Dec 2026 [LIVE].** Setup fee ₪300 + VAT, KYC fee ₪300 + VAT, a 2.9% payment processing fee, and NIS payouts around the 10th of each month for the previous month. These terms are **not available to a new campaign**. — [help 15191575](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **No "discontinued" article [LIVE].** A help-centre search for "discontinued" returns "We couldn't find any articles for: discontinued". A search for "private" returns the active private-campaign articles. — [help search "discontinued"](https://help.israeltoremet.org/en/?q=discontinued), [help search "private"](https://help.israeltoremet.org/en/?q=private)
- **Foundation track (not a fit) [LIVE].** Section 46, 501(c)(3) and other countries' receipts are available, with a flat 5% fee ("Credit card fee included"). However, "the funds are not paid to you. They are used to pay suppliers, or families in need". Suppliers are paid against invoices made out to "קרן ישראל גיבס", and 10% is held back until two months after the campaign ends. A Torah scribe could in principle be paid as a supplier this way, but general family help would not qualify unless "families who experience, and can show, economic need". — [Foundation fees & payouts](https://help.israeltoremet.org/en/articles/8057426-fundme-campaigns-through-the-israelgives-foundation-fees-and-payouts), [Tracks](https://help.israeltoremet.org/en/articles/10130258-fundme-fundraising-tracks-which-campaign-should-i-create)
- **Credibility signals [LIVE].** "Trusted by 5,000+ organizations since 2009". Every private campaign is reviewed before going live. — [israelgives.org/fundme](https://israelgives.org/fundme)
- **Campaign types available [LIVE].** Regular, team/ambassador, membership (recurring monthly), matching (up to 10×) and rewards. Donations can be one-time or recurring monthly. — [help 4095021](https://help.israeltoremet.org/en/articles/4095021-fundme-crowdfunding-with-no-platform-fee)
- **Competitor table, which conflicts with Giveback's own terms [LIVE].** IsraelGives lists Giveback at "5–7%" and Charidy/Causematch at "5–10%". See Q3 for Giveback's actual tiers. — [israelgives.org/fundme](https://israelgives.org/fundme)

### Inferences
- **Multi-purpose campaign:** the private track is defined only as funds "for yourself or your family". No purpose restriction appears beyond review and the KYC question "how the funds will be used", so a combined Torah + sefarim + family-help campaign looks allowed. This is not explicitly confirmed.
- **Refund trigger risk:** on a ₪400k campaign with thousands of donors, the ">₪999 refunds" trigger could easily be hit, pausing payouts for review. This is a practical risk to raise with IsraelGives before launching.
- **Cash flow:** money arrives with a lag of roughly 1–2 months, for example December donations are paid 1 February.

### Gaps
- Whether the 5% includes card processing for new private campaigns. The pages are silent and IsraelGives should confirm in writing.
- Whether donors can stay anonymous on private campaigns. Not found on the pages read.
- Whether installments (תשלומים), Apple Pay or Google Pay are enabled on private campaigns. The homepage advertises Apple/Google Pay and installments for organizations, but that is not confirmed for the private track.
- Bank-transfer or standing-order donations to a private campaign were not confirmed. Recurring monthly donations exist in FundMe generally.
- No maximum campaign size is stated.

---

## 3. Giveback (and Headstart): exact fees and terms

### Takeaway
Giveback's terms (updated 11.11.26) set tiered fees based on the final amount raised:
- Up to ₪50k: 9% + VAT.
- ₪50,001–150,000: 5% + VAT with the donor fee add-on, or 7.5% + VAT without it.
- Above ₪150,000: **3% + VAT with the donor fee add-on, or 5.5% + VAT without it.**

The fee is described as covering clearing. The default model is **all-or-nothing**. The "immediate charge" track needs a ₪250,000+ goal and is "for nonprofits and organizations only", with exceptions at management's discretion. Payout is 90% by the 15th of the month after the campaign ends and the balance about 90 days after the card charge. Payouts above ₪50,000 require face or biometric verification. Headstart itself could not be fetched.

### Cited Findings
- **Fee tiers [LIVE]:**
  - "14.3 עמלות הגיוס ייקבעו בהתאם לסכום הגיוס הסופי ולהפעלת תוסף העמלות".
  - "14.3.1 גיוס עד לסך של 50,000 ₪ (כולל) – 9% בתוספת מע"מ, מתוכה תקוזז עמלת התומכים."
  - "14.3.2 … 50,001 ₪ עד 150,000 ₪ – 5% בתוספת מע"מ, ותתווסף לה עמלת התומכים … אם המגייס יחליט שלא להפעיל את תוסף העמלות – … 7.5% בתוספת מע"מ."
  - "14.3.3 לגיוס בסך העולה על 150,000 ₪ – 3% בתוספת מע"מ, ותתווסף לה עמלת התומכים … שלא להפעיל את תוסף העמלות – … 5.5% בתוספת מע"מ."
  - Source: [Giveback תנאי שימוש](https://giveback.co.il/page/takanon)
- **Donor fee add-on [LIVE].** "לתומכים … ניתנת האפשרות להוסיף לתרומתם תרומה נוספת עבור עמלת הגיוס, בשיעור משתנה" (section 14.2). — [takanon](https://giveback.co.il/page/takanon)
- **What the fee covers [LIVE, partly ambiguous].** Section 14.1 says the fee "מיועדת לכיסוי העלויות התפעוליות והטכנולוגיות של הפלטפורמה, ואת שירותי הליווי, התמיכה והסליקה". Section 14.12 adds that "החברה, כמו גם גופים שלישיים לרבות חברות כרטיסי האשראי וחברת הסליקה באינטרנט, גובים עמלות שינוכו מסכום הגיוס הכללי". — [takanon](https://giveback.co.il/page/takanon)
- **Other fees [LIVE]:**
  - USD donations: an extra 2% + VAT (14.4).
  - Fee changes do not apply to a campaign already live (14.5).
  - Holding funds beyond 3 months: 1% + VAT per month (13.1).
  - Paying third parties (for example a scribe) from the funds: 1% + VAT for up to 5 payees, 1.5% + VAT above that (13.2).
  - Cancellation by the fundraiser: "₪500 או 3% בתוספת מע"מ מסך יעד הגיוס, על פי הגבוה" (section 17).
  - Source: [takanon](https://giveback.co.il/page/takanon)
- **All-or-nothing:**
  - "14.6 בפרויקטים שלא יגיעו ליעד הגיוס – לא יסלק הכסף" [LIVE] — [takanon](https://giveback.co.il/page/takanon)
  - FAQ: "ב giveback פרויקט חייב להשיג את יעד המימון שלו עד תאריך הסיום … אם יעד הגיוס לא הושג- הכסף מהתומכים לא מחויב". Cards are charged once the project reaches 100%, and immediately for donations made after that. [LIVE] — [Giveback FAQ](https://giveback.co.il/page/faq)
  - "No early close": "לא ניתן לסיים קמפיין מוקדם מתאריך היעד" [LIVE] — [Giveback FAQ](https://giveback.co.il/page/faq)
- **Immediate-charge track [LIVE-UI].** "מסלול המותנה בגיוס מינימלי של 250,000 ש"ח, המאפשר גיוס במתכונת של חיוב מיידי ולא מחייב הגעה ליעד הסופי … המסלול מיועד לעמותות וארגונים בלבד- יתכנו החרגות בהתאם לאישור הנהלת האתר ולגיוסים מתאימים." — [giveback.co.il](https://giveback.co.il/) (embedded site text)
- **Big-projects marketing claims [LIVE-UI], which conflict with the terms:**
  - "לגיוסים גדולים, כאלה שהיעד הראשוני שלהם הוא מעל 250,000 ש"ח … עמלה מופחתת של 5%, ליווי ייחודי ועוד."
  - "גיוס ללא עמלות … ככל שיותר תורמים מסמנים "V" … עלויות הגיוס יורדות ובממוצע מגיעות ל0.8%."
  - The 11.11.26 terms list 3% / 5.5% + VAT above ₪150k. — [giveback.co.il](https://giveback.co.il/) vs [takanon](https://giveback.co.il/page/takanon)
- **Payout [LIVE]:**
  - "14.8 החברה תעביר לידי המגייס 90% מכספי התומכים, בניכוי סכום העמלות, עד ה-15 לחודש העוקב לסיום הפרויקט … כספי הגיוס יועברו לחשבון הבנק של מגייס הפרויקט."
  - "14.9 יתרת התשלום תועבר למגייס לאחר כתשעים (90) ימים מיום חיוב כרטיסי האשראי."
  - Payment details and compliance must be completed by the 5th of the payout month, otherwise the payout moves a month (14.10).
  - Earlier payout is possible "בכפוף להסכמת החברה ולתשלום תוספת עמלה".
  - Source: [takanon](https://giveback.co.il/page/takanon)
- **Israeli bank account only [LIVE].** "בסיום הפרויקט הכסף יוכל לעבור רק לחשבון בנק בארץ". — [Giveback FAQ](https://giveback.co.il/page/faq)
- **KYC [LIVE]:**
  - The fundraiser must supply phone, address, ID number, tax-residency country and a bank account confirmation (7.2).
  - "5.10 … העברת כספי הגיוס למגייסים, בסכום של מעל 50,000 ש"ח … כפופות לתהליך אימות נוסף … על ידי אישור פנים או זיהוי ביומטרי".
  - The bank account must match "את יעד ומטרת הגיוס, וכן את פרטי המגייס" (14.13).
  - AML policy under צו איסור הלבנת הון (5.5–5.13).
  - Source: [takanon](https://giveback.co.il/page/takanon)
- **Purpose framing [LIVE-UI].** Giveback's editor guidance asks for "הצגת מטרה ברורה ומדידה - התורמים רוצים לדעת מה קורה בזכותם". — [giveback.co.il](https://giveback.co.il/)
- **Payment methods:**
  - Credit card [LIVE].
  - Bit is enabled on the site (`disableBitInAxis: false`). Bit is capped per payment: "סכום התשלום באמצעות bit אינו יכול לעלות על 5000 ש"ח", and "אנו לא מכבדים כרטיסי אמריקן אקספרס שמחוברים לביט". [LIVE-UI]
  - Monthly standing donation ("תרומה חודשית קבועה", cancellable in the personal area) [LIVE-UI].
  - Card-installment error messages exist in checkout ("לא ניתן לפצל סכום זה לתשלומים") [LIVE-UI].
  - Other methods: "אנא שלחו לנו מייל ל - team@giveback.co.il" [LIVE FAQ].
  - Sources: [giveback.co.il](https://giveback.co.il/), [FAQ](https://giveback.co.il/page/faq)
- **Anonymity [LIVE].** "מעוניין לתמוך בעילום שם? תוכל לבחור בכל שם משתמש פנוי וכך להסתיר את זהותך האמיתית". Supporter details pass to the fundraiser only if the project succeeds. — [Giveback FAQ](https://giveback.co.il/page/faq)
- **Operator [LIVE].** "קבוצת הדסטארט בע"מ, ח.פ. 514649524". Section 46 receipts are available only for "עמותה כשירה" or through the Keshet DAF mechanism. — [takanon](https://giveback.co.il/page/takanon)
- **Headstart:** www.headstart.co.il returned a 302 redirect to headstart.co.il, which is blocked in this session, so nothing was verified. [PRIOR] notes: 9% all-or-nothing reward platform (Tracxn / Haaretz 2018). IsraelGives' table describes Headstart as "Not 0% / No [always keep] / NIS only". — [IsraelGives help 4095021](https://help.israeltoremet.org/en/articles/4095021-fundme-crowdfunding-with-no-platform-fee)

### Inferences
- **Which tier applies:** the wording "ייקבעו בהתאם לסכום הגיוס הסופי" suggests one rate on the whole amount, not marginal brackets. A ₪400k campaign would then pay 3% + VAT on all ₪400k with the add-on, or 5.5% + VAT without it.
- **All-or-nothing risk at ₪300–500k:** a private family is not eligible by default for immediate charge, so if the goal is missed nothing is collected.
  - A common workaround is a lower, safe goal (for example ₪150–200k) that keeps collecting until the end date, since donations after 100% are charged immediately.
  - The fee bracket still follows the final total.
  - Alternatively, ask management for an immediate-charge exception, which the text allows.
- **Bit cap:** the ₪5,000-per-payment Bit limit is not binding for typical donations.
- **Multi-purpose:** a vague "general help for the family" goal may get pushback under the "clear, measurable goal" guidance. Presenting a budget (scribe, parchment and case, sefarim, family support amount) is safer.

### Gaps
- Whether card processing is fully included in the 3%/5.5% (14.1 vs 14.12) is not explicit.
- The size of the donor add-on ("בשיעור משתנה") is not stated.
- No Apple Pay or Google Pay found.
- No explicit maximum campaign size.
- Headstart's current terms could not be read.

---

## 4. Givechak (Tickchak group): terms and fees

### Takeaway
Givechak explicitly accepts family and private campaigns, uses keep-what-you-raise, and supports Bit, Apple Pay, Google Pay, up to 12 installments and standing orders. However, **its fee is not published**: the terms refer to a separate price list or quote. Money flows either through Tickchak's processor (fee deducted, balance transferred) or through the campaign manager's own terminal. The terms state the company does not verify campaign managers' identity. The ₪400k fee cannot be computed.

### Cited Findings
- **Family campaigns allowed; tax receipts only through a nonprofit [LIVE].** See Q1. — [givechak.co.il](https://givechak.co.il/)
- **Single fee, % not published [LIVE].** "עמלה אחת, שקופה. בלי הפתעות: עמלה אחת מהסכום שגויס, הסליקה במסוף שלכם, והכסף מגיע ישירות לעמותה." — [givechak.co.il](https://givechak.co.il/)
- **Pricing by separate quote [LIVE].** Use by campaign managers "עשוי להיות כפוף לתשלום עמלות … בהתאם למחירון החברה ולתנאים המסחריים כפי שיוצגו … בנפרד (לרבות באמצעות מסמך/הצעה/תמחור מקוונים … או הסכם נפרד)". — [Givechak/Tickchak תנאי שימוש](https://givechak.co.il/terms)
- **Two payment flows [LIVE].** "(א) באמצעות ספק סליקה חיצוני אשר באמצעותו הכספים משולמים לחברה, והחברה מנכה את העמלה הרלוונטית ומעבירה את היתרה … למנהל הקמפיין; או (ב) באמצעות מסוף סליקה … שנבחר ומחובר על ידי … מנהל הקמפיין". — [terms](https://givechak.co.il/terms)
- **No verification of campaign managers [LIVE].** "החברה אינה מתחייבת לבדוק את זהות מנהלי הקמפיינים, מטרות הקמפיין, או השימוש שייעשה בכספים שגויסו." — [terms](https://givechak.co.il/terms)
- **Keep-what-you-raise [LIVE].** "כל התרומות נשארות אצל המגייסים. אין אצלנו מודל של הכל או כלום." — [givechak.co.il](https://givechak.co.il/)
- **Payment methods [LIVE].** "הוראות קבע ועד 12 תשלומים". "Bit, Apple Pay ו-Google Pay, לפי הגדרת הקמפיין". Currencies are ILS, USD and EUR. — [givechak.co.il](https://givechak.co.il/)
- **Anonymity [LIVE].** Campaign pages offer "השאר ללא שם". — [givechak.co.il/eitan1](https://givechak.co.il/eitan1)
- **Scale [LIVE, self-reported]:**
  - "2.2 מיליארד ₪"; 7,241,496 donations from 1.86M donors; 5,658 campaigns of 500 organizations; 350 campaigns above ₪1M.
  - "קמפיין ממוצע אצלנו מסיים ב-133% מהיעד"; 79.9% of donations come through ambassadors.
  - The site also offers matching and bonus goals.
  - Source: [givechak.co.il](https://givechak.co.il/)
- **Operator [LIVE].** "חברת טיקצ'אק בע"מ ח.פ. 515676294, … ירושלים". — [terms](https://givechak.co.il/terms)
- **Historical rate [PRIOR].** An old Mako report cited 2% on one political campaign. This is not a standard rate. — [Mako](https://www.mako.co.il/finances-news/israel/Article-e981a29f3e86e71026.htm)

### Inferences
- Givechak's model is built around an organization's own terminal and a nonprofit receipt, and its own family example routes through a nonprofit. For a family without a terminal, flow (a), through Tickchak's processor, would apply. The fee must be quoted.
- The explicit "we don't verify campaign managers" clause weakens credibility with strangers compared with IsraelGives (reviews every private campaign, plus KYC) and Giveback (AML, KYC, biometric checks above ₪50k).

### Gaps
- Fee %, payout timing for flow (a), KYC requirements and any caps were not published. A written quote from Givechak (WhatsApp 052-3121483 per the site) is needed.
- No native Torah-letter grid was seen on Givechak. [PRIOR] notes say its sister site Tickchak sells "a letter in a Torah" as a ticket item at ₪70 per letter, but this was not verified today.

---

## 5. JGive: is there a personal-cause route through a "host amuta"? Terms and fees

### Takeaway
JGive's live terms limit fundraising to registered nonprofits with ניהול תקין and Section 46 approval. **No self-serve personal-cause or host-amuta route was found on the live site.** The [PRIOR] ynet description of private requests paired with a host nonprofit, and the 2024 Torah example where a partner amuta passed funds to a family, cannot be confirmed as a current product. If an amuta agreed to host, JGive's published nonprofit fees would apply, plus whatever the amuta itself requires.

### Cited Findings
- **Nonprofits only [LIVE].** See Q1. — [JGive תנאי שימוש](https://www.jgive.com/solutions/terms-of-use)
- **Fee table [LIVE]:**

  | Item | PAYG | Jgive+ | Enterprise |
  |---|---|---|---|
  | Campaign-page platform fee | 2.9% | 1.5% | 0–2% |
  | Charity-page platform fee | 3.5% | 3.5% | 3.5% |
  | Collect pages | No platform fee | No platform fee | No platform fee |
  | Card processing (payme), per donation, plus VAT | 1.4% + ₪0.50 | 1% + ₪0.50 | 0.8% + ₪0.50 |

  Bit through Payme costs the plan's processing rate + 0.5%, plus a ₪25 + VAT one-time setup. Bank transfers have a ₪500 minimum. — [JGive עמלות](https://www.jgive.com/about/fees)
- **Plan prices [LIVE].** PAYG is ₪0/month. Jgive+ is ₪220/month or ₪2,200/year. Enterprise is "לעמותות שמגייסות מעל ₪300,000 בשנה". All payment options are listed: "Bit, Apple Pay, Google Pay, Paybox". — [JGive charities pricing](https://www.jgive.com/solutions/charities/charities-pricing)
- **Example [PRIOR].** "Sefer Torah in memory of Shmuel Gad Rachamim": partner organization "Ish Tzaddik Hayah" verified the case and transferred the funds to the family. — [JGive 174939](https://www.jgive.com/new/en/usd/donation-targets/174939)
- **JGive help-centre search [SNIPPET].** It surfaced no article describing a private person raising through a host amuta. — [intercom.help/jgive-support (search results)](https://intercom.help/jgive-support/he/collections/14421079-עמותות)

### Inferences
- **Hypothetical cost through a host amuta on PAYG (₪400k, ~2,000 donations):**
  - Platform fee: 2.9% = ₪11,600.
  - Processing: 1.4% = ₪5,600 + VAT ₪1,008.
  - Per-transaction: ₪0.50 + VAT × 2,000 = ₪1,180.
  - **Total ≈ ₪19,388 (≈4.85%).** VAT on the platform fee is not stated; the page says "בלי מע"מ שמתווסף בסוף".
  - The amuta may add its own overhead and decides how and whether money reaches the family.
- **Same campaign on Jgive+:** 1.5% + 1% + VAT + ₪0.59 × 2,000 = 6,000 + 4,720 + 1,180 = **₪11,900**, plus the subscription (₪2,200/year).
- **Fit:** not a fit for "money paid directly to the family" without an amuta. An amuta paying out "general financial help" to a private family is also constrained by its own purposes.

### Gaps
- Could not confirm whether JGive still runs a "personal cause via host amuta" programme, or on what terms.

---

## 6. GoFundMe: is Israel supported?

### Takeaway
No. GoFundMe's live pricing page lists 20 supported countries and Israel is not among them. An Israeli family could only be served by an organizer in a supported country who receives the funds and passes them on. That means USD/foreign-currency donations, no Bit, and an unsuitable setup for Israeli donors.

### Cited Findings
- **Supported-country table [LIVE].** The table ("Fundraising for an individual or business in another country? See pricing below") lists exactly: United States, Australia, Austria, Belgium, Canada, Denmark, Finland, France, Germany, Ireland, Italy, Luxembourg, Mexico, Netherlands, Norway, Portugal, Spain, Sweden, Switzerland and United Kingdom. Israel is absent. US fee: 2.9% + $0.30 per donation, $0 platform fee, optional donor tip. — [GoFundMe pricing](https://www.gofundme.com/pricing)
- **The help-centre country article itself was blocked.** It is linked from [GoFundMe questions](https://www.gofundme.com/c/questions) at support.gofundme.com/…/360001972748-Countries-supported-on-GoFundMe. A search snippet says "there are currently 20 countries where we can send funds". [SNIPPET] — [support.gofundme.com 360001972748](https://support.gofundme.com/hc/articles/360001972748)
- **Unsupported-country beneficiaries [SNIPPET].** "The organizer will be personally responsible for receiving the funds, then delivering the funds outside of GoFundMe". — [GoFundMe: Raising funds for someone in an unsupported country](https://support.gofundme.com/hc/en-us/articles/115010242608-Raising-funds-for-someone-in-an-unsupported-country)

### Inferences
- Excluded for this scenario.

### Gaps
- None material.

---

## 7. Torah-letter ("pick a letter") platforms that allow private families: TorahClick, Bpay, others

### Takeaway
None of the three viable platforms (IsraelGives, Giveback, Givechak) shows a native letter-grid feature. They can only sell letters, columns or parshiot as donation or reward tiers. **TorahClick** (native letter/word grid, said to allow family campaigns) and **Bpay** (Torah-letter template, nonprofit SaaS on a monthly subscription) could not be fetched (hosts blocked). Their fees and terms remain unverified.

### Cited Findings
- **TorahClick [PRIOR/SNIPPET].** Built to fund writing a Torah by selling letters or words. Buyers' or honorees' names are marked, anonymity is possible, and a receipt and certificate are emailed. "Anyone can open a campaign for a family, community or public Torah, subject to oversight." — [torahclick.com](https://www.torahclick.com/)
- **Name confusion [SNIPPET].** A Nov 2026 press release describes "ToraClick" (toraclick.com) as a non-profit tool to *read or trace* the Torah in your own handwriting. That is a different product from letter sales. — [Jewish Link, 26 Nov 2026](https://jewishlink.news/?p=415239)
- **Bpay [PRIOR].** A fundraising system for nonprofits, yeshivas and synagogues with a fixed monthly subscription, 0% platform commission, connection to 13 processors, standing orders, Section 46 receipts and a ready Torah "letter" template. Self-reported; the subscription price is unknown. — [bpay.co.il](https://bpay.co.il/)
- **Givechak [LIVE].** Supports custom counters and tiers ("71% מהקמפיינים כוללים התאמות ייחודיות: מונים, תגים, חלוקה ל-12"), but no letter grid was seen. — [givechak.co.il](https://givechak.co.il/)

### Inferences
- **Bpay** depends on the organization's own clearing terminal and receipts, so it is unlikely to suit a private family without a merchant account. Not verified.
- **Practical letter option for a private family:** run the main campaign on IsraelGives or Giveback with tiers such as "אות ₪X / מילה / פסוק / עמודה / פרשה / ספר תהילים / ספר", and keep a separate letter list. Alternatively, ask TorahClick for terms once its host can be reached.

### Gaps
- TorahClick fees, payout recipient, KYC and whether private families are really accepted: unverified (host blocked).
- Bpay pricing: unverified (host blocked).

---

## 8. Bit and PayBox personal or group collection: can a private individual receive ₪300–500k?

### Takeaway
No.
- **PayBox (verified live):** a personal user can receive ₪50,000 per year (Basic) or ₪100,000 per year (Plus) "ללא עמלות". A Basic balance is capped at ₪50,000, and each payment is capped at ₪4,000.
- **Bit (search snippets only; official site blocked):** a fee applies on cumulative receipts above ₪25,000 per calendar year. Reports put it at 0.8% from 1 May 2026, rising to 1.1% from 1 Jan 2027. One article cites a ₪7,000 daily cap and a ₪20,000 balance cap.

Neither app offers a public campaign page, credibility signals or receipts.

### Cited Findings
- **PayBox groups [LIVE].** "העברת כסף לקבוצה ואיסוף הכסף לא עולים לכם שקל … יכול להיות שהבנק שלכם יגבה עמלה על המשיכה לחשבון". Only the group manager can withdraw. — [PayBox קבוצות](https://www.payboxapp.com/groups)
- **PayBox limits [LIVE]:**
  - "במסלול Basic אפשר לקבל עד 50,000 ש"ח בשנה ללא עמלות"; "במסלול PayBox Plus אפשר לקבל עד 100,000 ש"ח בשנה ללא עמלות".
  - Basic "מאפשר להחזיק ביתרה עד 50,000 ש"ח בכל רגע נתון".
  - Payers: up to ₪10,000/month in total, "מגבלה של עד 4,000 ₪ לפעולה בודדת"; the ₪1,000/month limit from a non-PayBox card "לא תחול על העברה לקבוצות".
  - Plus costs "החל מ-4.90 ש"ח לחודש".
  - Sources: [PayBox FAQ](https://www.payboxapp.com/faq), [PayBox מסלולים](https://www.payboxapp.com/plans)
- **Bit [SNIPPET]:**
  - Bank Hapoalim announced (Nov 2024) a fee on receipts above ₪25,000 per calendar year, initially 0.6% on the excess only. — [Bank Hapoalim press release 14.11.24](https://www.bankhapoalim.co.il/he/about/press-releases/news-14-11-24)
  - Later reports: 0.8% from 1 May 2026, 1.1% from 1 Jan 2027, a daily cap of ₪7,000 and a ₪20,000 balance cap. — [ice.co.il](https://www.ice.co.il/consumerism/news/article/1140979), [Bizportal](https://www.bizportal.co.il/financialconsumerism/news/article/20038919)
  - An annual ₪100k ceiling is mentioned but unclear.
  - The official site www.bitpay.co.il returned an Incapsula block (403).

### Inferences
- Both apps are unusable as the main channel for ₪300–500k from strangers. Even if allowed, Bit's 0.8–1.1% on the excess plus the caps make it impractical.
- Bit is better used *inside* IsraelGives or Giveback, both of which accept Bit donations.

### Gaps
- Bit's official current limits and fees (host blocked).
- Whether PayBox group balances count against the manager's annual receive limit (not stated).

---

## 9. Comparison table and total fee on a ₪400,000 campaign

### Takeaway
On published numbers, **Giveback with the donor fee add-on (3% + VAT = ₪14,160)** and **IsraelGives FundMe private with heavy donor tipping** are the cheapest for the family. IsraelGives costs ₪23,954 if no donor tips, ₪12,154 if half of donation value is tipped, and ₪354 if every donor tips at least 5%.

Giveback carries the all-or-nothing risk unless management grants immediate charge. IsraelGives carries a payout lag (about 1–2 months), the ">₪999 refunds" review trigger, and an unconfirmed point on whether card processing is extra. Givechak is unpriced. JGive, GoFundMe, Bit and PayBox do not fit.

### Cited Findings
All facts in the table come from the sources cited in Q2–Q8.

| | **IsraelGives FundMe – private** | **Giveback** | **Givechak** | **JGive** | **GoFundMe** | **PayBox group / Bit** |
|---|---|---|---|---|---|---|
| Private family, no amuta, paid to family? | **Yes**: "raise funds for yourself or your family … paid to your own bank account" [LIVE] | **Yes**: "אני אדם פרטי"; "יזמים פרטיים" [LIVE/LIVE-UI] | **Yes**: "גיוס המונים לאדם פרטי ולמשפחה" [LIVE]; showcase example uses an amuta | **No**: nonprofits with ניהול תקין + 46 only [LIVE] | **No**: Israel not supported [LIVE] | Technically yes, but capped |
| Multi-purpose incl. family help | Not restricted; KYC asks use of funds [LIVE]; not explicit | Social/community projects incl. "הקמת משפחה"; needs a "clear, measurable goal"; bank account must match the goal [LIVE] | "עזרה למשפחה" listed [LIVE] | n/a | n/a | n/a |
| Platform fee | **5% per donation; 0% when the donor tips ≥5%** [LIVE] | **>₪150k: 3% (with donor add-on) or 5.5% (without)**; ₪50–150k: 5% / 7.5%; ≤₪50k: 9% [LIVE] | Unpublished, by quote [LIVE] | 2.9% campaign page (PAYG) [LIVE] | $0 | 0 |
| Card processing | Not listed separately for new campaigns (unconfirmed); old model 2.9% [LIVE] | Fee "covers … clearing" (14.1), but 14.12 mentions third-party fees [LIVE] | On own terminal or deducted by Tickchak [LIVE] | 1.4% + ₪0.50 + VAT [LIVE] | 2.9% + $0.30 (US) | Bit 0.8% above ₪25k/yr [SNIPPET] |
| Fixed fees | KYC ₪300 + VAT [LIVE] | None; ₪500 or 3% penalty if the fundraiser cancels; 1%/month holding after 3 months [LIVE] | ? | Jgive+ ₪220/mo (optional) | none | PayBox Plus from ₪4.90/mo |
| VAT on fees | Yes, "Fees do not include VAT" [LIVE] | Yes, "בתוספת מע"מ" [LIVE] | ? | Processing + VAT [LIVE] | incl. | — |
| Credit card / installments | Card yes; installments on private track unconfirmed | Card yes; installment checkout strings exist [LIVE-UI] | Card, up to 12 תשלומים [LIVE] | — | — | — |
| Bit / Apple Pay / Google Pay / PayPal | Bit + PayPal yes [LIVE]; Apple/Google Pay advertised generally, unconfirmed for private | Bit yes, max ₪5,000 per payment [LIVE-UI]; Apple/Google Pay not found | Bit, Apple Pay, Google Pay [LIVE] | — | — | — |
| Bank transfer / standing order | Recurring monthly exists in FundMe [LIVE]; transfer unconfirmed | Monthly standing donation [LIVE-UI]; other methods on request [LIVE] | הוראות קבע [LIVE] | — | — | — |
| Keep-what-you-raise? | **Yes** (min ₪5,000 before first payout) [LIVE] | **No, all-or-nothing**; immediate charge only for ≥₪250k goals, "לעמותות וארגונים בלבד" with exceptions [LIVE/LIVE-UI] | **Yes** [LIVE] | — | — | — |
| Payout timing & method | Bank transfer, 1st of the 2nd month after the donation month; min ₪500 per payout [LIVE] | 90% by the 15th of the month after the end; balance ~90 days after charge; Israeli bank only [LIVE] | ? | — | — | Manual withdrawal |
| KYC | Bank account + hora'at keva before launch; KYC (ID, use of funds, PEP) at ₪5,000; within 180 days [LIVE] | ID no., address, tax residency, bank confirmation; **face/biometric check for payouts >₪50k** [LIVE] | **Company does not verify managers** [LIVE] | — | — | App KYC |
| Caps | None stated; refunds >₪999 or >10% pause payouts [LIVE] | None stated [LIVE] | ? | — | — | PayBox ₪50k/₪100k per year; Bit see Q8 |
| Donor anonymity | Not verified | Yes, any free username [LIVE] | Yes, "השאר ללא שם" [LIVE] | — | — | — |
| Torah-letter feature | No (tiers/rewards only) | No (rewards/tiers) | No grid; custom counters | No | No | No |
| Section 46 receipt | No (private) [LIVE] | Only through a qualifying amuta [LIVE] | Only through an amuta [LIVE] | Yes (amuta) | No | No |
| **Total fee, ₪400,000** | **₪23,954** with no tips (5% + VAT = ₪23,600, plus ₪354 KYC); ₪12,154 if 50% of volume is tipped; ₪354 if all tip ≥5%. If a 2.9% processing fee also applied (unconfirmed): +₪11,600 | **₪14,160** with add-on (3% + VAT); **₪25,960** without (5.5% + VAT) | Cannot compute | Not direct; through a host amuta on PAYG ≈ ₪19,388 at ~2,000 donations | n/a | n/a |

**₪ sensitivity at 18% VAT:**
- **₪300k:** IsraelGives with no tips ₪18,054. Giveback ₪10,620 (with add-on) or ₪19,470 (without).
- **₪500k:** IsraelGives with no tips ₪29,854. Giveback ₪17,700 (with add-on) or ₪32,450 (without).

### Inferences
- **Lowest certain cost:** Giveback's 3% + VAT tier (with the donor add-on enabled) is the lowest *guaranteed* published platform cost at ₪300–500k, about 3.54% of the total. However, it is all-or-nothing for a private family, Section 46 is unavailable, and payouts above ₪50k need biometric verification.
- **Potentially cheapest:** IsraelGives private can be cheaper, approaching ₪354 total, but only if most donors leave a 5%+ tip. Its no-tip worst case (5.99%) is about the same as Giveback without the add-on (6.49%). It is keep-what-you-raise, which suits a ₪300–500k goal with an uncertain finish.
- **Credibility with strangers:** both IsraelGives (review before launch, KYC, operating since 2009) and Giveback (Headstart Group, AML and KYC) are stronger than Givechak, whose terms state it does not verify campaign managers.
- **Before signing**, the family should get written confirmation of:
  - (a) IsraelGives: whether card processing is extra on new private campaigns, and how the >₪999 refund review works at this scale.
  - (b) Giveback: the donor add-on rate, whether immediate charge can be granted for a private ₪300k+ campaign, and that no separate clearing fee is deducted.

### Gaps
- IsraelGives: card-processing inclusion and donor anonymity.
- Giveback: donor add-on %.
- Givechak: entire price list.
- TorahClick and Bpay terms (blocked hosts).
- Official Bit limits (blocked host).
- Headstart terms (blocked host).
- No platform states an explicit maximum campaign size.

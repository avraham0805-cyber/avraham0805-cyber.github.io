# Legal, tax, banking and trust aspects of a large PRIVATE family crowdfunding campaign in Israel (₪300,000–500,000, multi-purpose: Torah scroll for the father + Tehillim/sefarim + family support), and how to avoid problems

> **Method note for the report writer (read first).**
> - **Fact base (Dec 13, 2026).** WebFetch failed with DNS errors for every host, including the ones the coordinator listed as allowed. `curl` through the proxy **did** reach some of them, so facts marked **[LIVE]** come from pages fetched in full this session:
>   - the Money Laundering Authority's crowdfunding typology paper (gov.il PDF);
>   - IsraelGives/FundMe's Terms of Service and two help-center articles;
>   - Givechak's terms;
>   - PayBox's "groups" page.
>
>   Kol Zchut, most gov.il HTML pages, bhol.co.il and prog.co.il returned HTTP 403 (bot blocking). bitpay.co.il redirected to a blocked Bank Hapoalim host. **Everything else is from search-engine snippets or summaries, marked [SNIPPET].** Check those on the live page before relying on them.
> - **Dates.** Older items are flagged with their dates.
> - **Not advice.** Nothing here is legal, tax or halachic advice. **[LAWYER]**, **[ACCOUNTANT]** and **[RAV]** mark where a professional is needed.
> - **Scenario (updated by the user).** The Torah scroll **stays in the family's ownership** and will be **lent (השאלה) to a synagogue**, which has not been chosen yet and may or may not have an amuta. The family runs **one private campaign**, all the money goes to the family, and **no part goes through an amuta**. Section 7 covers the loan agreement and how to describe ownership on the campaign page.
> - **Earlier work.** Background from the earlier round is in `research_notes/מימון המונים להכנסת ספר תורה/legal_tax_practical.md`. Where this file relies on that file's sources, it cites them again.

---

## 1. Tax: are crowdfunding donations to a private family taxable, is there Tax Authority guidance, are there reporting duties, and does the split (living expenses vs. Torah scroll) matter?

### Takeaway
Israel has no gift tax, and a genuine gift is not one of the "sources" of income in section 2 of the Income Tax Ordinance. Money that strangers give the family with nothing in return is therefore *generally* not taxable, whether it pays for the Torah scroll or for living expenses. Two things change that: anything given in return (a service, a product or advertising), or a link to the recipients' business. **No Israel Tax Authority (רשות המסים) circular or ruling on donation-based crowdfunding for individuals was found.** Donors get **no סעיף 46 credit**. With ₪300–500k from the public, see an accountant **before launch**.

### Cited Findings
**General rule: gifts are not income**
- Tax-adviser and press sources agree that a gift is not a "source" listed in section 2 of the Ordinance and so is not taxed. Israel has no dedicated gift tax. The exemption depends on good faith: a "gift" that disguises payment for a service or product promotion is income, and so is a gift where the recipient expected something in return. — [SNIPPET] [zcpa.co.il – מיסוי מתנות בישראל](https://zcpa.co.il/Article/gift-tax-israel-planning); [y-tax.co.il – מתי מתנה חייבת במס](https://y-tax.co.il/when-is-a-gift-subject-to-tax/); [keren-law.co.il – מס על מתנות](https://www.keren-law.co.il/%D7%9E%D7%99%D7%A1%D7%95%D7%99-%D7%9E%D7%AA%D7%A0%D7%95%D7%AA/); [Ynet – קיבלתם מתנה? אולי אתם חייבים במס (older)](https://www.ynet.co.il/articles/0,7340,L-5137906,00.html); [Globes – לא כל מתנה פטורה ממס (older)](https://www.globes.co.il/news/article.aspx?did=1001323831)
- **Consideration makes it income.** Attorney and CPA Jack Balanga, quoted in Ynet in an older article (c. 2016–17), said the Tax Authority's position is that money received for a service (publicity, a blessing, advice) is taxable "even without a legal obligation to pay and even without an expectation of payment". — [SNIPPET] [Ynet, "צריכים כסף? כך פועלת שיטת מימון ההמונים"](https://www.ynet.co.il/articles/0,7340,L-4906654,00.html)
- **Supreme Court, ע"א 3159/19 אבוחצירא נ' פקיד שומה (2020):** a rabbi's "court" was held to be a business, and followers' "donations" for blessings and amulets were held taxable ("ברכה או קמע אמנם אינם מוצר מדף אבל הם בהחלט שירות בעל ערך מסחרי"). — [SNIPPET] [judgment PDF (capitax)](https://www.capitax.co.il/Attachments/3159-19-1.pdf); [Makor Rishon](https://www.makorrishon.co.il/news/276779/)
- A lawyer's answer on a legal forum: money collected for a friend (e.g., after a house fire) is not taxable if it is all used for that purpose and passed to the friend, including through a crowdfunding platform. — [SNIPPET] [lawforums.co.il Q320958](https://www.lawforums.co.il/question/320958/)
- **Reward or commercial crowdfunding is different.** One article says the Tax Authority treats reward crowdfunding as a "random transaction of a commercial nature" (עסקה אקראית בעלת אופי מסחרי), taxable net of expenses. — [SNIPPET, from earlier round] [wesocial.co.il](https://www.wesocial.co.il/%D7%9B%D7%9C-%D7%94%D7%9E%D7%90%D7%9E%D7%A8%D7%99%D7%9D/%D7%92%D7%99%D7%95%D7%A1-%D7%94%D7%9E%D7%95%D7%A0%D7%99%D7%9D-%D7%90%D7%9C-%D7%AA%D7%A9%D7%9B%D7%97-%D7%90%D7%AA-%D7%94%D7%A9%D7%95%D7%AA%D7%A3-%D7%A9%D7%9C%D7%9A-%D7%9E%D7%A1-%D7%94%D7%9B%D7%A0/)

**Tax Authority on crowdfunding for individuals (no formal policy)**
- A Calcalist commentary, "מימון המונים: הגבול הדק בין חמלה ציבורית לניצול של חוקי המס" (date not confirmed), argues the Tax Authority should issue a formal policy separating humanitarian crowdfunding from other models. It says funding linked to the recipient's economic activity (e.g., raising for a business) may already be income. It also says donations for private individuals are legitimate private gifts but cannot be routed through an NGO to get a tax benefit. — [SNIPPET] [Calcalist](https://www.calcalist.co.il/local_news/article/sycwmkqzwe). This is an opinion column, not an official position.
- The Tax Authority told an NGO that it could not apply section 46 to a crowdfunding campaign for an individual (the Netanyahu legal-defense campaign) and that the NGO's receipts were improper (Mako, c. 2021). — [SNIPPET] [Mako](https://www.mako.co.il/finances-news/israel/Article-37497d530e17e71026.htm)
- Section 46 credits apply only to donations to a public institution with section 46 approval. — [SNIPPET] [gov.il – מדריך זיכוי ממס על תרומות ליחידים](https://www.gov.il/he/pages/tax-credit-for-donations-to-individuals)
- **[LIVE]** FundMe (IsraelGives), private-campaign track: "Tax receipts: none. Donations to a private person are not tax-deductible." — [FundMe private campaigns: fees and payouts](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts). Its Terms of Service say the same: private-campaign donations "אינן מוכרות לצורכי מס, ולא מונפקות בגינן קבלות מס" (§7.10). — [Israel Toremet Terms of Service](https://www.israeltoremet.org/terms_of_service)
- **[LIVE]** The IsraelGives ToS §6.4 makes organizers and **beneficiaries** responsible for any taxes due on donations they receive ("עליכם לחשב, לדווח ולשלם את סכום המס הנכון"). — [Israel Toremet ToS](https://www.israeltoremet.org/terms_of_service). This shifts responsibility to the user. It does not say tax is due.

**Reporting large sums**
- One tax-adviser site says cash gifts above **₪400,000 a year** must be reported in the annual return. **Unverified.** No official source was found, and the search tool itself flagged it as needing confirmation. — [SNIPPET] (summary of search results incl. [law-tip.co.il](https://www.law-tip.co.il/%D7%94%D7%90%D7%9D-%D7%9E%D7%AA%D7%A0%D7%94-%D7%9B%D7%A1%D7%A4%D7%99%D7%AA-%D7%9E%D7%94%D7%94%D7%95%D7%A8%D7%99%D7%9D-%D7%97%D7%99%D7%99%D7%91%D7%AA-%D7%91%D7%9E%D7%A1/) and [zcpa.co.il](https://zcpa.co.il/Article/gift-tax-israel-planning))
- Tax-adviser sources advise documenting gifts and keeping transfer confirmations. The source of the money may be checked later, e.g., when a flat is bought or sold, or in a capital declaration (הצהרת הון). — [SNIPPET] same sources

### Inferences
- **Living expenses vs. Torah scroll.** No source draws a tax line between the two. Both are gifts if nothing is given in return. The tax risk comes from *consideration* and *business links*, not from the purpose. For this family that means:
  - (a) If the father or a family member is a **professional sofer** and campaign money pays for his own writing, the money could look like payment for his work. **[ACCOUNTANT]**
  - (b) Don't sell anything. Avoid priced "packages" where a donor gets a defined service, such as named prayers by a famous rabbi in return for a set amount. Symbolic certificates or dedication pages are probably fine. Abuhatzira is about a rabbi's paid "court"; a family thanking donors is far from that. Still, keep the campaign framed as gifts. **[ACCOUNTANT]**
  - (c) If a family member is **self-employed (עוסק)**, keep campaign money out of the business account so it can't be confused with business income.
- **Means-tested benefits.** If the family gets income-tested benefits (e.g., Bituach Leumi income support, arnona discounts, daycare subsidies), a ₪300–500k inflow may affect eligibility or need reporting. **Not researched in this session.** Flag for the accountant. **[ACCOUNTANT]**
- **When to see an accountant:** before launch (to confirm "gift" treatment and any reporting duty given the size), if any family member files annual returns or is self-employed, and when the campaign closes (to keep a file that explains the source of the money for any future הצהרת הון).

### Gaps
- No official Tax Authority circular, ruling or FAQ on donation crowdfunding received by individuals was found. The official gov.il and Kol Zchut pages could not be fetched (403).
- The ₪400k gift-reporting threshold could not be verified.
- No source says whether gifts from **strangers** (as opposed to relatives) are treated differently. The "gift" doctrine, as summarized, doesn't depend on who the donor is.
- A gov.il page titled "דיווח על תרומות שניתנו לאדם אחר (טופס 1217ב)" appeared in search ([gov.il](https://www.gov.il/he/service/itc1217b)), but it could not be read (403), and its relevance to recipients is unclear.

---

## 2. Banking and anti-money laundering: what happens when ₪300–500k from many donors reaches a private account, and how the cash law affects cash and checks at the ceremony

### Takeaway
Israel does not regulate "classic" donation crowdfunding itself. But banks and payment platforms are subject to the anti-money-laundering regime, and the Money Laundering Authority has told them what crowdfunding red flags look like. Expect KYC from any platform before payout, possible questions from the bank about source of funds, and possible holds or reserves. Money spent in line with the stated purpose, received electronically and documented is what keeps a campaign clear. The cash ceiling between private individuals is **₪15,000** (since 1.8.2022, still cited in 2026 sources), and it reportedly applies to gifts. Check rules were tightened again from **1 April 2026**.

### Cited Findings
**Regulatory position and red flags**
- **[LIVE]** The Money Laundering and Terror Financing Prohibition Authority (הרשות לאיסור הלבנת הון ומימון טרור) paper "פעילות מימון המונים – היבטי הלבנת הון ומימון טרור" (Dec 2021) says:
  - "Classic" donation crowdfunding "אינו מוסדר ואינו מפוקח על ידי אף רגולטור בארץ" (it is not under the Securities Authority either).
  - The national risk assessment of Nov 2021 did not rate crowdfunding as high-risk. However, classic crowdfunding "עלול להיות מנוצל לפעילות בלתי חוקית".
  - Once funds reach the organizer, neither donors nor the platform can verify that they are used as declared.
  - Risk falls when regulated bodies (banks, card companies) are part of the money flow.

  — [gov.il PDF](https://www.gov.il/blobFolder/dynamiccollectorresultitem/typologies-crowdfunding-aml-cft-050122/he/professional-docs_typologies_crowdfunding_aml_cft_050122.pdf)
- **[LIVE]** The same paper lists real unusual-activity reports (דיווחים בלתי רגילים) that banks filed about crowdfunding. Several match a private family campaign:
  - "חשבון הלקוח זוכה בהעברה בנקאית מחשבון עמותה X, הלקוח ציין כי מקור הכספים הוא בקמפיין שבוצע דרך אתר מימון המונים עבור משפחה נזקקת והלקוח הוא איש הקשר..."
  - A customer who made many small card charges on a crowdfunding site, funded by cash deposits "from donors", and who was not the registered contact for the project.
  - A couple who withdrew cash "to buy a burial plot" from a trust account that had received a crowdfunding campaign for rebuilding a destroyed house.
  - A campaigner whose donor list showed donors living in Lebanon.

  — [gov.il PDF](https://www.gov.il/blobFolder/dynamiccollectorresultitem/typologies-crowdfunding-aml-cft-050122/he/professional-docs_typologies_crowdfunding_aml_cft_050122.pdf)
- **[LIVE]** The paper's red flags (דגלים אדומים) for crowdfunding — [same PDF](https://www.gov.il/blobFolder/dynamiccollectorresultitem/typologies-crowdfunding-aml-cft-050122/he/professional-docs_typologies_crowdfunding_aml_cft_050122.pdf):
  - The organizer is not the registered contact.
  - Charges come from the organizer's own card.
  - Source of support is unknown (cash, crypto, prepaid cards).
  - Many charges come from one card.
  - Money comes from or goes to risk countries.
  - **"שימוש חריג בכספים שגויסו"**: the destination doesn't match the campaign purpose, funds go to an unrelated third party, funds are **withdrawn in cash**, or use and stated reason don't match.
  - **"סכום הגיוס חריג ביחס למהות הפרויקט"**: the amount raised is out of proportion to the project.
  - The project **disappears online** after fundraising.
  - A donor gives beyond his means.
- Banks are subject to the Prohibition on Money Laundering Law, 5760-2000, and the order that applies to them. They must examine unusual activity and report it. Lawyers' sites say banks can freeze accounts pending documents on the source of funds, and that a good answer is a chain of documents, not an oral explanation. — [SNIPPET] [lawyersivan.co.il](https://www.lawyersivan.co.il/bank-account-freeze-investigation); [daga-law.co.il](https://www.daga-law.co.il/%D7%94%D7%A7%D7%A4%D7%90%D7%AA-%D7%97%D7%A9%D7%91%D7%95%D7%9F-%D7%91%D7%A0%D7%A7/); [eshimony-law.co.il](https://www.eshimony-law.co.il/%D7%A2%D7%95%D7%A8%D7%9A-%D7%93%D7%99%D7%9F-%D7%91%D7%A0%D7%A7%D7%99%D7%9D-%D7%A2%D7%95%D7%A8%D7%9A-%D7%93%D7%99%D7%9F-%D7%9E%D7%99%D7%A1%D7%99%D7%9D/%D7%97%D7%A9%D7%91%D7%95%D7%9F-%D7%91%D7%A0%D7%A7-%D7%AA%D7%95%D7%A9%D7%91-%D7%97%D7%95%D7%A5-%D7%94%D7%A7%D7%A4%D7%90%D7%AA-%D7%9B%D7%A1%D7%A4%D7%99%D7%9D). Bank of Israel Proper Conduct Directive 411 is the banks' AML/source-of-funds framework (cited in a crypto context). — [SNIPPET] [vtaxlaw.co.il](https://www.vtaxlaw.co.il/insights/tax-regulation-news/crypto-to-bank-transfer)

**Platform KYC, holds and reserves**
- **[LIVE]** FundMe private campaigns (help article "Updated this week"; new terms for campaigns opened from **1 December 2026**) — [FundMe private campaigns: fees and payouts](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts):
  - Open to "private individuals in Israel", "for yourself or your family"; funds are paid to your own bank account; NIS only.
  - The team reviews every private campaign before it goes live. A bank account and a hora'at keva (direct debit) are required.
  - After ₪5,000 is raised, a KYC form must be completed. It asks **how the funds will be used**, for personal details, a valid ID photo, whether you are or are related to a senior public figure (PEP), and a signed declaration.
  - KYC must be done within 180 days or the campaign may be cancelled.
  - Fees: 5% per donation, or 0% when the donor tips at least 5%. KYC fee ₪300. Prices exclude VAT.
  - Payout on the 1st of the second month after the donation month; minimum ₪500.
  - **"If refunds on your campaign go over 10% of its donations, or over NIS 999, we stop payouts and review the campaign."**
  - **"We may also postpone a payout if our team classifies your campaign as high-risk."**
- **[LIVE]** **Conflict:** The IsraelGives ToS §7.10 still lists the older private-campaign terms (₪500 + VAT setup fee, 2.9% processing, NIS and foreign currency accepted). The help article says those terms apply only to campaigns opened **before** 1 Dec 2026. The help center is newer. — [Israel Toremet ToS](https://www.israeltoremet.org/terms_of_service) vs. [help article](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)
- **[LIVE]** IsraelGives ToS — [Israel Toremet ToS](https://www.israeltoremet.org/terms_of_service):
  - §6.1(א): users must cooperate with any request for evidence. The platform may "לסרב, להתנות, להשעות, להקפיא או לחסום" donations, accounts, campaigns or transfers.
  - §7.7: it may hold a **reserve against chargebacks, refunds and fraud for up to 120 days**.
  - §7.6: full ("long-form") KYC applies where more than ₪50,000 is raised in 6 months. This clause is written for organizations.
- **[LIVE]** The FundMe help text also shows that donors can pay a private campaign **by Bit or PayPal** through the platform. — [help article](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)

**Cash law (החוק לצמצום השימוש במזומן)**
- **₪15,000** is the cash ceiling for a transaction between two private individuals. Above that, cash is allowed up to the lower of 10% of the transaction or ₪15,000. The ceiling with a business (עוסק) is ₪6,000. 2026 sources repeat these figures, and one says gifts are covered up to ₪15,000 in cash. — [SNIPPET] [zcpa.co.il – חוק המזומן 2026](https://zcpa.co.il/Article/cash-law-restrictions-2026); [attorneyatlaw.co.il – חוק המזומן 2026](https://attorneyatlaw.co.il/%D7%97%D7%95%D7%A7-%D7%94%D7%9E%D7%96%D7%95%D7%9E%D7%9F/); [lin-sinai.co.il](https://lin-sinai.co.il/%D7%97%D7%95%D7%A7-%D7%94%D7%9E%D7%96%D7%95%D7%9E%D7%9F-%D7%91%D7%99%D7%A9%D7%A8%D7%90%D7%9C-2026-%D7%9E%D7%94-%D7%9E%D7%95%D7%AA%D7%A8-%D7%9E%D7%94-%D7%90%D7%A1%D7%95%D7%A8-%D7%95%D7%9E/); [hagag-cpa.co.il](https://www.hagag-cpa.co.il/%D7%A0%D7%99%D7%94%D7%95%D7%9C-%D7%A2%D7%A1%D7%A7-%D7%95%D7%A0%D7%99%D7%9B%D7%95%D7%99-%D7%9E%D7%A1-%D7%91%D7%9E%D7%A7%D7%95%D7%A8/%D7%97%D7%95%D7%A7-%D7%94%D7%9E%D7%96%D7%95%D7%9E%D7%9F/). The ₪15,000 individual limit took effect **1.8.2022** (down from ₪50,000). A Tax Authority presentation says the limits apply to gifts and donations too. — [SNIPPET, from earlier round] [Ynet](https://www.ynet.co.il/economy/article/bkyrd5r2q); [Tax Authority presentation (BOI site)](https://www.boi.org.il/media/0g3dsff2/מצגתרשותהמסים.pdf); [gov.il simulator](https://www.gov.il/he/service/reduced-useofcash-simulator)
- **Checks.** Between private individuals, a check without a named payee is reportedly allowed only up to ₪5,000. **Amendment No. 2**, in force **1 April 2026** and explained in Income Tax Circular 06/2026, limits the cash part when a check or note is exchanged for cash (check-cashing, "פריטה"). Sources **disagree** on the figure: one says a private person may not receive or endorse a check over ₪5,000 without the payee named; another says check-discounting by a private person is capped at ₪6,000 cash. A draft Arrangements Law proposal to cap holding cash at ₪200,000 and ban cashing checks over ₪6,000 is **only a draft**. — [SNIPPET] (search summary of [talkil.co.il](https://talkil.co.il/cash-law-2026/), [attorneyatlaw.co.il](https://attorneyatlaw.co.il/%D7%97%D7%95%D7%A7-%D7%94%D7%9E%D7%96%D7%95%D7%9E%D7%9F/), [eddiecpa.com](https://www.eddiecpa.com/articles/%D7%94%D7%97%D7%95%D7%A7-%D7%A6%D7%9E%D7%A6%D7%95%D7%9D-%D7%94%D7%A9%D7%99%D7%9E%D7%95%D7%A9-%D7%91%D7%9E%D7%96%D7%95%D7%9E%D7%9F/), [bitancpa.com](https://bitancpa.com/knowledge/%D7%9E%D7%94-%D7%9E%D7%95%D7%AA%D7%A8-%D7%95%D7%9E%D7%94-%D7%90%D7%A1%D7%95%D7%A8-%D7%91%D7%AA%D7%A9%D7%9C%D7%95%D7%9D-%D7%91%D7%9E%D7%96%D7%95%D7%9E%D7%9F-5a9b31))
- Penalties: private individuals face administrative fines. There is criminal exposure for fraudulent evasion. — [SNIPPET] same summary

### Inferences (best practice, not legal fact)
- **Set up and documentation:**
  - Open a **separate bank account** (or sub-account) used only for the campaign, in the name of the person named as organizer/beneficiary on the campaign page. The IMPA red flag "organizer is not the registered contact" argues against routing money through a relative's account.
  - **Tell the bank in advance.** Give the branch a PDF of the campaign page, the platform's payout statements, and the budget.
  - **Keep a "source of funds file":** campaign page snapshots, donor list exported from the platform or PayBox, payout reports, sofer contract and invoices, receipts for sefarim, and a summary ledger. This is the "chain of documents" lawyers say answers a bank's query.
- **Spend in line with the stated purpose and avoid large cash withdrawals.** IMPA lists cash withdrawal and mismatched use as red flags. Pay the sofer and sellers by bank transfer against invoices.
- **Prefer one regulated platform** (card clearing plus KYC) as the main channel. IMPA says risk falls when banks and card companies are in the money flow. Don't take cash for the online campaign.
- **Expect delays.** FundMe pays monthly, a month and more in arrears, and may hold a reserve or postpone payouts for "high-risk" campaigns. Don't commit the final payment to the sofer until the funds have actually been paid out.
- **Cash or checks at the ceremony (הכנסה):** ask donors to give by transfer or card through the campaign link. Any single donor's cash gift must stay **≤ ₪15,000**. Deposit checks into the campaign account rather than cashing them with a check-casher. Write the family's name as payee on checks. Give every cash or check donor a written thank-you note or receipt and log it.
- **Donors abroad:** money from abroad is normal for Jewish campaigns. IMPA flags only "risk countries". Keep the donor list available.

### Gaps
- No Israeli bank's published policy on incoming crowdfunding money for private customers was found. No documented case was found of an Israeli bank freezing a genuine family's campaign account.
- The exact check-cashing figure under Amendment No. 2 (₪5,000 vs. ₪6,000) needs checking against Circular 06/2026. The Kol Zchut and gov.il pages were blocked.
- No source says whether the ₪15,000 cash limit counts per donor, per event or cumulatively. Reading it per transaction (per donor gift) is an inference.

---

## 3. Transparency and legal risk of a MULTI-PURPOSE campaign: what to disclose, criminal and civil exposure, platform terms, chargebacks, and Israeli cases

### Takeaway
Platform terms (the contractual layer) **require** organizers to give accurate, complete, clear information, to describe how funds will be used, and to use them that way. In criminal law the risk is the offence of **obtaining by fraud (קבלת דבר במרמה, Penal Law §415)**, which needs a false representation. Israeli prosecutions found so far involve **fake** campaigns, not genuine families. The practical protection for a mixed-purpose campaign is a **published budget and split**: amounts or percentages for the Torah scroll, Tehillim/sefarim and family support, plus a rule for surplus or shortfall. Then report against that budget.

### Cited Findings
**Platform terms**
- **[LIVE]** IsraelGives ToS — [Israel Toremet ToS](https://www.israeltoremet.org/terms_of_service):
  - §6.1: "כמארגנים, עליכם לספק מידע מדויק, מלא וברור על המגבית שלכם... אתם אחראים לתאר כיצד ישמשו הכספים ולוודא שהם אכן משמשים למטרה זו."
  - §6.2(ד): donors are invited to report a campaign that is "not raising or using the funds for its stated purpose", and "ואנו נחקור".
  - §6.2(ג): the platform may contest a donor's chargeback on the basis of the donor's authorization.
- **[LIVE]** Givechak (Tickchak Ltd.) terms — [givechak.co.il/terms](https://givechak.co.il/terms):
  - Campaign managers are "האחראים הבלעדיים לדיוק, נכונות ותוקף חוקי של התוכן".
  - Uploaded content must be "מדויק ואינו מטעה".
  - Users must follow the law, including "חוקי הגיוס והפרסום, חוקי המס והגנת הצרכן".
  - A donation is a contract between the donor and the campaign owner.
  - The company "אינה מתחייבת לבדוק את זהות מנהלי הקמפיינים, מטרות הקמפיין, או השימוש שייעשה בכספים".
- **[LIVE]** FundMe stops payouts and reviews a campaign when refunds exceed 10% of donations or ₪999. — [help article](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)

**Criminal law**
- §415 of the Penal Law (קבלת דבר במרמה) has a basic offence and an aggravated form (סיפא, "בנסיבות מחמירות"). Courts treat aggravating circumstances as raising the penalty, judged by how the offence was done, the sums involved and repetition. — [SNIPPET] [gov.il court decision PDF](https://www.gov.il/BlobFolder/dynamiccollectorresultitem/decision60639-12-24/he/60639-12-24.pdf); [Globes – יסודות העבירה של קבלת דבר במירמה (older)](https://www.globes.co.il/news/article.aspx?did=126982)

**Israeli cases (all fake or impersonation campaigns, or disputes over who ran the campaign)**
- **Yokneam:** three residents were arrested and an indictment was to be filed for posing online as relatives of hostages, murdered people and evacuees. They raised at least ₪100,000. Charges included fraud, obtaining by deceit, impersonation and conspiracy (c. 2023–24). — [SNIPPET] [Ynet – arrest](https://www.ynet.co.il/news/article/bkqvaqn00a); [Ynet – indictment](https://www.ynet.co.il/news/article/bkiu2ult6)
- **Tel Aviv:** a man posing as a cancer patient and naval commando raised about ₪30,000 through a PayPal link opened in another person's name and spent it on himself. — [SNIPPET] [Kikar HaShabbat](https://www.kikar.co.il/police/s93goa)
- **Fake pages** collected thousands of dollars "for the rehabilitation" of released hostages. The families said the campaigns weren't theirs and went to the police. — [SNIPPET] [Ynet](https://www.ynet.co.il/news/article/syagantp1l)
- **Civil dispute (Kochav Yaakov fire):** a widower is suing a company that ran a campaign in his family's name without, he says, his approval or a signed agreement. The page counter showed $52,044. The company says $44,943 was actually received, and that a large part went to campaign costs. He says he got under ₪30,000. — [SNIPPET] [Israel Hayom](https://www.israelhayom.co.il/news/local/article/21657633)
- **Older, nonprofit (not crowdfunding):** an indictment against a former chairman of Agudat Tzeirei Chabad for obtaining about ₪3.5 million in donations by fraud. — [SNIPPET] [Calcalist (older)](https://www.calcalist.co.il/local/articles/0,7340,L-3671824,00.html)
- **Abroad:** IMPA cites a 2018 US case in which a couple and a partner raised over $400,000 for a supposedly homeless veteran friend, spent it on themselves, and had to repay donors. — [LIVE] [IMPA PDF](https://www.gov.il/blobFolder/dynamiccollectorresultitem/typologies-crowdfunding-aml-cft-050122/he/professional-docs_typologies_crowdfunding_aml_cft_050122.pdf)

**Chargebacks**
- Card disputes go to the card issuer, and the merchant (here the platform) must provide evidence. — [SNIPPET, from earlier round] [Bizportal consumer guide](https://www.bizportal.co.il/financialconsumerism/news/article/20015375)
- IsraelGives keeps a reserve of up to 120 days. — [LIVE] [ToS §7.7](https://www.israeltoremet.org/terms_of_service)

### Inferences (best practice)
- **What to disclose on the page:**
  1. **Who receives the money:** "all donations are paid to [named family member]'s private account; this is a private campaign, not a charity; no tax receipts."
  2. **The split.** Publish a budget table, e.g., Torah scroll ₪X (sofer and parchment, case/מעיל, ceremony), Tehillim books ₪Y (quantity, distribution plan), other sefarim ₪Z, family support ₪W. Alternatively: "first ₪X to the Torah scroll and sefarim, everything beyond goes to family support." Percentages or a priority order both work. What matters is that a donor can tell what share of the gift ends up as living expenses.
  3. **Surplus or shortfall rule:** e.g., the shortfall is covered by the family; the surplus goes to family support (or to more sefarim).
  4. **Ownership of the scroll** (see section 7): owned by the family, lent to a synagogue.
  5. **Platform fees** deducted.
- **Why this matters legally.** §415 needs a false representation. A clear budget, with spending reported against it, makes a later claim of deception hard to sustain. Vagueness ("for the Torah scroll", then most of the money spent on the household) is the scenario that invites complaints, refund demands, platform reviews and chargebacks. The FundMe refund threshold, 10% or ₪999, is low. A handful of upset donors could freeze payouts.
- **Don't let anyone else run the campaign in the family's name** without a written agreement (the Israel Hayom dispute). If a professional campaign company is hired, sign a contract that sets its fee, who owns the page, and how money flows. **[LAWYER]**
- Allow optional **earmarking**, e.g., a "letter in the scroll" tier versus a "help the family" tier, so donors choose. Report each pot separately.

### Gaps
- **No Israeli case was found** in which a *genuine* family campaign was investigated for spending differently than described. All cases found are impersonation or fake campaigns, or a dispute with a campaign company.
- The maximum penalties under §415 (commonly given as 3 years, 5 years aggravated) were **not verified** from a primary source this session.
- No consumer-protection authority guidance on private donation campaigns was found.

---

## 4. Bit and PayBox: personal receiving limits, suitability for large sums, risks

### Takeaway
Neither app can carry a ₪300–500k campaign. A **private Bit** account reportedly has a **₪100,000 annual receiving cap** (including groups) and charges **0.8% on receipts above ₪25,000 a year** (from 1 May 2026), reportedly rising to **1.1% from 1 January 2027**. PayBox reportedly allows ₪50,000 a year (₪100,000 with its card) on the basic plan. PayBox groups are good for record-keeping, but the group manager legally owns the money. Use them only as a side channel, or let donors pay *by Bit through the platform* (FundMe supports this).

### Cited Findings
- **Bit fee:** 0.8% on money received above ₪25,000 per calendar year, only on the part above the threshold, from **1 May 2026** (up from 0.6%). Bank Hapoalim said it affects about 7% of users. — [SNIPPET] [Bizportal](https://www.bizportal.co.il/general/news/article/20029982); [Walla](https://finance.walla.co.il/item/3828696); [Geektime](https://www.geektime.co.il/bit-is-raising-prices/)
- **Bit fee from 1 January 2027:** reportedly rises from 0.8% to 1.1% above ₪25,000 a year. — [SNIPPET] [Israel National News](https://www.israelnationalnews.com/news/438343); [Jerusalem Post](https://www.jpost.com/business-and-innovation/all-news/article-917986)
- **Bit receiving cap:** ₪100,000 a year for private Bit, including group collections (doubled from ₪50,000 per JPost). Separately, the maximum balance held in Bit was raised from ₪20,000 to ₪50,000 (INN). — [SNIPPET] [tapio.co.il – מגבלות ביט 2026](https://tapio.co.il/blog/bit-transfer-limits/); [Jerusalem Post](https://www.jpost.com/business-and-innovation/all-news/article-917986); [INN](https://www.israelnationalnews.com/news/438343)
- **PayBox (Discount Bank):** up to ₪50,000 a year received free on the basic plan, and ₪100,000 for PayBox card holders. Snippets are ambiguous about whether this is a fee-free threshold or a hard cap. — [SNIPPET] [INN](https://www.israelnationalnews.com/news/438343). Both apps began charging fees for heavy receivers in January 2025 after Bank of Israel approval. — [SNIPPET] [Globes](https://en.globes.co.il/en/article-payment-apps-bit-and-paybox-to-charge-fees-from-january-1001483104)
- **[LIVE] PayBox groups** — [payboxapp.com/groups](https://www.payboxapp.com/groups):
  - The manager "הוא הבעלים של הכספים" and is the only one who can move them.
  - "מטעמים רגולטוריים אי אפשר להגדיר יותר ממנהל אחד לכל קבוצה."
  - All data can be exported to Excel. The manager decides whether members see the funds and who paid.
  - It is free, but "יכול להיות שהבנק שלכם יגבה עמלה על המשיכה לחשבון".
- **[LIVE]** FundMe accepts Bit and PayPal donations into a private campaign (the tip is added to the donation and deducted at payout). — [FundMe help](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts)

### Inferences
- The caps alone rule out Bit or PayBox as the main channel: even ₪300k is 3× Bit's reported private cap. Personal-app receipts also land in one individual's account with no campaign-level record visible to donors. That is weaker for trust and for the bank file.
- Practical use: a **PayBox group** for close family or the ceremony (Excel export goes into the records), or a "pay by Bit" button **inside** the platform, which doesn't count against the family's personal Bit cap. That last point is an inference from how the platform processes payments; confirm with FundMe.
- **Business Bit / PayBox for business** tracks exist (search results: [tapio.co.il – עמלות ביט לעסקים](https://tapio.co.il/blog/bit-business-fees/), [theboss.co.il](https://theboss.co.il/bit-vs-paybox-business/)). They are for registered businesses and would make the money look like business income, so they are not suitable here.

### Gaps
- Official Bit and PayBox limit pages could not be fetched (bitpay.co.il redirected to a blocked Bank Hapoalim host; payboxapp.com renders limits client-side). The figures above come from press and blog snippets.
- No source says what Bit or PayBox do when an account exceeds its cap (blocking, documents requested).

---

## 5. Building trust with strangers without a nonprofit

### Takeaway
Strangers lose a nonprofit's built-in safeguards (Registrar oversight, 46 status), so trust has to come from **verifiability**: platform KYC, named and checkable people (the sofer, endorsing rabbis, the receiving synagogue once chosen), a public budget and regular reporting. The IMPA red-flag list shows what makes a campaign look suspicious: anonymous organizer, amount out of proportion to the project, disappearing after raising, cash.

### Cited Findings
- **Platform vetting as a trust signal:** FundMe reviews every private campaign before it goes live and requires KYC (ID, use of funds, PEP declaration) before payout. — [LIVE] [FundMe help](https://help.israeltoremet.org/en/articles/15191575-fundme-private-campaigns-fees-and-payouts). Givechak, by contrast, says it does **not** check organizers' identity, goals or use of funds. — [LIVE] [givechak.co.il/terms](https://givechak.co.il/terms)
- **What looks suspicious** (IMPA red flags): the organizer is not the registered contact; the organizer seems not to know the project; the amount is out of proportion to the project's nature; the online presence disappears after fundraising. — [LIVE] [IMPA PDF](https://www.gov.il/blobFolder/dynamiccollectorresultitem/typologies-crowdfunding-aml-cft-050122/he/professional-docs_typologies_crowdfunding_aml_cft_050122.pdf)
- **Impersonation risk:** fake pages using real families' stories raised money for released hostages; the families warned the public. — [SNIPPET] [Ynet](https://www.ynet.co.il/news/article/syagantp1l)
- **Forged rabbinic signatures:** the Chief Rabbinate issued a public warning after a rabbi was indicted for giving couples certificates bearing signatures of rabbis who had no contact with them. Not a fundraising case, but it shows forged rabbinic signatures happen. — [SNIPPET] [Kipa](https://www.kipa.co.il/%D7%97%D7%93%D7%A9%D7%95%D7%AA/%D7%94%D7%A8%D7%91%D7%A0%D7%95%D7%AA-%D7%94%D7%A8%D7%90%D7%A9%D7%99%D7%AA-%D7%A4%D7%A8%D7%A1%D7%9E%D7%94-%D7%90%D7%96%D7%94%D7%A8%D7%94-%D7%AA%D7%A7%D7%93%D7%99%D7%9E%D7%99%D7%AA-%D7%A0%D7%92%D7%93/)
- **Private family campaigns exist on Givechak**, e.g., "רגע לפני קריסה – מצילים את משפחת חוטר" (target ₪1,000,000) and "נותנים גב למעיין שפיץ". — [SNIPPET, from earlier round] [givechak.co.il/choter](https://givechak.co.il/choter); [givechak.co.il/shpitz](https://givechak.co.il/shpitz)
- **Real Torah-scroll campaigns** use letter and parasha tiers (≈₪1,000 a letter, ₪1,250–2,500 a parasha), personal "ambassador" pages and itemized budgets (e.g., ₪170k = writing ≈₪140k + case ≈₪20k + ceremony ≈₪10k). — [SNIPPET, from earlier round] [IsraelGives campaign 22342](https://my.israelgives.org/he/campaign/22342); [IsraelGives FundMe "Harush"](https://my.israelgives.org/he/fundme/Harush)
- **[LIVE]** PayBox groups let the manager export who paid to Excel (useful for a public "thank you" list or a ledger). — [payboxapp.com/groups](https://www.payboxapp.com/groups)

### Inferences (best practice; none of this is a legal requirement)
- **Rabbinic letters (מכתב המלצה / הסכמה):** get letters from rabbis who **personally know** the family. Publish them as scans with a contact route (the rabbi's office or a gabbai) so donors can verify them. Ask the rabbi to say specifically what he vouches for: the family's honesty, the plan, and that he or a named person will oversee the funds. A rabbi or respected community figure who agrees to act as **"נאמן" / supervisor** of the money (co-signing large payments, or at least receiving monthly statements) adds a lot.
- **Sofer transparency:** name the sofer and give his kashrut/qualification certificate (תעודת הסמכה) and the supervising body. Publish the contract price, the scroll's specification (size, script, parchment level, מהודר or not) and the timeline. Show photos or video of writing milestones (start, each חומש, הגהה/computer check, completion).
- **Budget and ledger:** publish the budget table (section 3). Post updates at fixed intervals (e.g., monthly) with amount raised, amount paid out (sofer installments, sefarim purchases with invoices) and amount set aside for family support. Post a final report after the הכנסה. Stay online after the campaign; "disappearing" is an IMPA red flag.
- **Tehillim and sefarim:** state how many will be printed or bought, at what unit cost, the supplier, and where they will go (e.g., distributed free, placed in the synagogue, dedication label text). Photograph the delivery.
- **Identity:** state the organizer's real name and relationship to the beneficiary, and keep that person the platform's registered contact (IMPA red flag otherwise). Publish one official link and warn donors about copycat pages.
- **The "family support" part:** say it plainly. Hiding it is the main trust risk. A short, dignified explanation of the family's situation, optionally confirmed in the rabbi's letter, works better than vagueness.

### Gaps
- prog.co.il and bhol.co.il returned 403, so no community discussions of private campaigns could be read.
- No study or published guide on what makes Israeli *private* family campaigns succeed was found. The advice above is inference from the regulatory red flags and from campaign examples.

---

## 6. Halachic points worth flagging (each needs a rav)

### Takeaway
Three separate questions need a rav, ideally before launch, so the page can say what donors may use:
- **(a) Maaser for the Torah-scroll part.** Poskim differ. Rav Ovadia Yosef's line is that a man fulfilling his *own* mitzvah of writing a scroll should not use maaser. Others allow maaser for a share, especially in hardship. Here, though, the scroll belongs to *another* family, which raises a further question of whether that counts as tzedakah at all.
- **(b) Maaser for the family-support part.** This is generally fine *if the family is genuinely needy*.
- **(c) Partnership and ownership** of a scroll funded by many people (see section 7).

### Cited Findings
- **Maaser for writing a Torah scroll, strict view:** Rav Ovadia Yosef. One who wants to fulfil the mitzvah himself should not do it with maaser money, because an obligatory mitzvah should be done from one's own (חולין) money. He may combine part maaser and part own money (Yabia Omer). — [SNIPPET] [Halacha Yomit Q4175](https://halachayomit.co.il/he/QuestionDetails.aspx?ID=4175). Yeshivat Kisse Rachamim agrees and cites Meshiv Davar II:75 and Maharam Schick YD 230. — [SNIPPET] [ykr.org.il Q10783](https://www.ykr.org.il/question/10783/)
- **Lenient view:** Din uTeshuva (din.org.il, 2017) cites poskim permitting maaser for writing a Torah scroll, especially in hardship ("בשעת הדחק... מוטב שישתתף בתרומה למימון כתיבת ספר תורה"). — [SNIPPET] [din.org.il – כתיבת ספר תורה ממעשר כספים](https://din.org.il/2017/01/24/%D7%9B%D7%AA%D7%99%D7%91%D7%AA-%D7%A1%D7%A4%D7%A8-%D7%AA%D7%95%D7%A8%D7%94-%D7%9E%D7%9E%D7%A2%D7%A9%D7%A8-%D7%9B%D7%A1%D7%A4%D7%99%D7%9D/). Search results also say women, who are exempt from the mitzvah, can use maaser more simply. — [SNIPPET] [Hidabroot Q254740](https://www.hidabroot.org/question/254740); [kolhalashon PDF](https://www.kolhalashon.com/PDF/Shiurim/41745/41745573.pdf)
- **Maaser to a needy family:** maaser may go to needy relatives one has no halachic duty to support, and needy relatives come first. Don't give all of it to family; give part to other poor people. — [SNIPPET] [Toraland – מעשר כספים לבני משפחה](https://www.toraland.org.il/%D7%A9%D7%90%D7%9C%D7%95%D7%AA-%D7%95%D7%AA%D7%A9%D7%95%D7%91%D7%95%D7%AA/%D7%97%D7%91%D7%A8%D7%94-%D7%95%D7%9E%D7%A9%D7%A4%D7%97%D7%94/%D7%9C%D7%A4%D7%A0%D7%99-%D7%9E%D7%99%D7%95%D7%9F/%D7%94%D7%93%D7%A8%D7%9B%D7%94/%D7%9E%D7%A2%D7%A9%D7%A8-%D7%9B%D7%A1%D7%A4%D7%99%D7%9D-%D7%9C%D7%91%D7%A0%D7%99-%D7%9E%D7%A9%D7%A4%D7%97%D7%94/). Real need (e.g., an avrech without money) is permitted like any gift to the poor; luxuries are not. — [SNIPPET] [sheilot.com 8297](https://sheilot.com/il/articles/view/8297/); see also [chesed.co.il – למי נותנים מעשר](https://chesed.co.il/maaser-lemi/); [col.org.il – לאלו מטרות ניתן להפריש מעשר](https://col.org.il/show_news.rtx?artID=21522)
- **Partnership in writing a scroll:** Rabbi Eliezer Melamed (Peninei Halacha) says today's custom is to fulfil the mitzvah in partnership. Some hold one does not fulfil it that way, but one may rely on the lenient view, since some hold there is no mitzvah today at all. — [SNIPPET, from earlier round] [Yeshiva.org.il – Peninei Halacha 58147](https://www.yeshiva.org.il/midrash/58147); [Arutz 7](https://www.inn.co.il/news/683552). The earlier round reported that din.org.il is stricter on partnership; that specific din.org.il page was not re-checked this session.
- **Gift vs. loan to a synagogue:** if the giver did not say, local custom decides. — [SNIPPET, from earlier round] [Yeshiva.org.il 58589](https://www.yeshiva.org.il/midrash/58589/filter?desc=true)

### Inferences
- **Questions for the rav (put the answers on the page):**
  1. May donors use **maaser** for (i) the Torah-scroll share, (ii) Tehillim and sefarim, and (iii) family support? Likely answers by analogy: (iii) yes, if the family is truly needy; (ii) commonly accepted for sefarim given away for public learning (not sourced here); (i) disputed, especially since the scroll will be **privately owned** by the family, not given to the public.
  2. Do donors become **halachic partners** in the scroll (and so fulfil the mitzvah), or are they giving a **full gift to the father** so he alone owns it? These two models conflict. If donors are partners, the "family owns it" claim is less clean, and inheritance and removal decisions could involve them. The rav should word a donor declaration such as "אני נותן חלקי במתנה גמורה ל... לצורך כתיבת ספר התורה".
  3. Is it proper to name the scroll "for the father" when the public funds it? What dedication wording should go on the case or mantle?
- Splitting the page into separate tiers ("letter in the scroll" vs. "support the family") also lets donors follow their own rav on maaser.

### Gaps
- No source directly addresses **maaser for a privately owned scroll funded by the public**. That needs a rav.
- No source on Tehillim and sefarim specifically was retrieved.

---

## 7. (Added at the user's request) The scroll stays family-owned and is LENT to a synagogue: the written loan agreement, the will clause, moving or closure, and how to describe ownership on the campaign page

### Takeaway
Beit-din rulings show that scrolls placed in synagogues without clear written terms produce disputes over gift vs. loan, inheritance, synagogues selling "private" scrolls, and damage. The fixes:
- A **written loan agreement (הסכם השאלה)** saying the scroll stays in the family's **full ownership** and may be taken back.
- A matching clause in the **father's will**.
- Clear wording on the campaign page that donors are giving **a gift to the family, not a donation to a synagogue**. No tax receipts, and the synagogue is not yet chosen.

Templates exist (Din Torah, Mishpetei Eretz, Toraland, Unisyn, soferstam). A rav/dayan and a lawyer should adapt one. **[RAV] [LAWYER]**

### Cited Findings
**Templates**
- **Din Torah sample "הסכם השאלת ספר תורה":** the scroll remains in the lender's full ownership. The borrower is defined as the **amuta**, not an individual. The borrower may not remove the scroll from the synagogue without the lender's permission except for repairs. — [SNIPPET, from earlier round] [dintora.org Show_article 1106](https://www.dintora.org/Show_article/1106). A second version "for signing" is published by Mishpetei Eretz. — [SNIPPET] [dintora.org Show_article 379](https://www.dintora.org/Show_article/379)
- **Toraland model contract:** today almost every scroll is insured against fire and theft. The template suggests the lender pay the synagogue an annual share of the insurance cost. — [SNIPPET] [Toraland – הסכם השאלת ספר תורה](https://www.toraland.org.il/%D7%9E%D7%90%D7%9E%D7%A8%D7%99%D7%9D/%D7%9B%D7%9C%D7%9B%D7%9C%D7%94-%D7%95%D7%9E%D7%A9%D7%A4%D7%98/%D7%9E%D7%A9%D7%A4%D7%98-%D7%94%D7%AA%D7%95%D7%A8%D7%94/%D7%94%D7%A1%D7%9B%D7%9D-%D7%94%D7%A9%D7%90%D7%9C%D7%AA-%D7%A1%D7%A4%D7%A8-%D7%AA%D7%95%D7%A8%D7%94/)
- **Deposit agreement (הסכם הפקדה) on soferstam.co.il:** the owners may borrow the scroll from time to time in coordination with the synagogue or yeshiva management. Repair costs from wear fall on the party the contract names, and the scroll goes for repair within a month of finding a problem. — [SNIPPET] [soferstam.co.il](https://www.soferstam.co.il/content.aspx?PageId=22&lang=he)
- The World Organization of Orthodox Synagogues and Communities (Unisyn) publishes a "הסכם להשאלת ספר תורה" (content not retrieved). — [SNIPPET] [unisyn.org.il](https://unisyn.org.il/%D7%94%D7%A2%D7%A9%D7%A8%D7%AA-%D7%91%D7%AA%D7%99-%D7%94%D7%9B%D7%A0%D7%A1%D7%AA/%D7%9E%D7%90%D7%9E%D7%A8%D7%99%D7%9D/452-%D7%94%D7%A1%D7%9B%D7%9D-%D7%9C%D7%94%D7%A9%D7%90%D7%9C%D7%AA-%D7%A1%D7%A4%D7%A8-%D7%AA%D7%95%D7%A8%D7%94). A 2014 blog sample includes the synagogue undertaking to install an ark. — [SNIPPET] [Yonatan Shtencel blog](http://yonatanshtencel.blogspot.com/2014/04/blog-post_26.html). An Asif PDF titled "הסכם השאלת ספר תורה" also exists. — [SNIPPET] [asif.co.il](https://asif.co.il/wpfb-file/20_2-pdf-9/)

**Why lend rather than give**
- A halachic article explains that owners lend rather than give or dedicate (הקדש) a scroll partly to keep the option of taking it if the owners or heirs move. — [SNIPPET] (search summary; most likely the [Asif PDF](https://asif.co.il/wpfb-file/20_2-pdf-9/), attribution unconfirmed)
- Yeshiva.org.il Q&A recommends a loan agreement in which the synagogue undertakes to look after the scroll, with disputes resolved in din Torah or before an agreed dayan. — [SNIPPET, from earlier round] [Yeshiva.org.il ask 30131](https://www.yeshiva.org.il/ask/30131)
- A memorial-scroll provider recommends an orderly loan agreement with the synagogue board stating explicitly that the family may withdraw the scroll at any time. — [SNIPPET, from earlier round] [kadish.org.il/tora](https://kadish.org.il/tora/)

**Beit-din disputes that the agreement should prevent**
- A private scroll was sold by the synagogue. The partial ruling relied on the principle that a scroll known to belong to someone before it was placed remains his (case of a scroll lent by Holocaust-survivor parents). The final ruling reportedly ordered its return and compensation. — [SNIPPET] [psakim.org 1576](https://www.psakim.org/Psakim/File/1576); [psakim.org 1577](https://www.psakim.org/Psakim/File/1577)
- A scroll donated to a synagogue was damaged. The search summary says the court ordered return plus about ₪3,000 compensation. The exact facts were not verified. — [SNIPPET] [beitdin.org.il 285](https://www.beitdin.org.il/Article/285); [beitdin.org.il 286](https://www.beitdin.org.il/Article/286); [INN – מי אחראי לספר תורה שניזוק?](https://www.inn.co.il/news/464563)
- Once the donor is established as owner, he may move the scroll to another synagogue of his choice. — [SNIPPET] [psakim.org 461](https://www.psakim.org/Psakim/File/461)
- In a claim to return a scroll to a synagogue, the court left the status quo in place. The summary says the lack of a valid signed agreement was decisive. — [SNIPPET] [psakim.org 14404](https://www.psakim.org/Psakim/File/14404)
- A widow sued for return of a scroll her husband and son had placed, saying it had been given as a deposit. Outcome not in the snippet. — [SNIPPET] [yeshiva.org.il psakim 638](https://www.yeshiva.org.il/psakim/file/638)
- In an inheritance dispute, gabbaim claimed a scroll for the synagogue. The ruling discusses Shulchan Aruch/Mahari Kolon vs. Rashal on whether an unstated placement is a dedication. — [SNIPPET, from earlier round] [psakim.org 907](https://psakim.org/Psakim/File/907?highlight=)
- Liability: a synagogue that borrowed holy books for its own use and kept them there is exempt for theft. — [SNIPPET, from earlier round] [din.org.il, Feb 2022](https://din.org.il/2022/02/02/%D7%94%D7%A9%D7%90%D7%9C%D7%AA-%D7%A1%D7%A4%D7%A8-%D7%AA%D7%95%D7%A8%D7%94-%D7%95%D7%A1%D7%A4%D7%A8%D7%99-%D7%A7%D7%95%D7%93%D7%A9/). The agreement should therefore set out insurance and liability expressly.

**Will**
- When a scroll is lent, the will should state explicitly that the scroll is among the items bequeathed. — [SNIPPET, from earlier round] [Toraland – ירושת ספר תורה](https://www.toraland.org.il/%D7%A9%D7%90%D7%9C%D7%95%D7%AA-%D7%95%D7%AA%D7%A9%D7%95%D7%91%D7%95%D7%AA/%D7%9B%D7%9C%D7%9B%D7%9C%D7%94-%D7%9E%D7%A9%D7%A4%D7%98-%D7%95%D7%9E%D7%9E%D7%95%D7%A0%D7%95%D7%AA/%D7%9C%D7%A4%D7%A0%D7%99-%D7%9E%D7%99%D7%95%D7%9F/%D7%9E%D7%A9%D7%A4%D7%98-%D7%94%D7%AA%D7%95%D7%A8%D7%94/%D7%99%D7%A8%D7%95%D7%A9%D7%AA-%D7%A1%D7%A4%D7%A8-%D7%AA%D7%95%D7%A8%D7%94/)

### Inferences (checklist for the rav/dayan and lawyer; not sourced as a single document)
**Loan agreement contents**
1. **Parties.**
   - Owner: the father by name, or named family members, with a succession line (e.g., "and after him his heirs per his will").
   - Borrower: the synagogue's **amuta** where one exists, as in the Din Torah template.
   - **If the synagogue has no amuta:** have the gabbaim / va'ad sign "on behalf of the congregation" and personally, with a beit-din arbitration clause. This is weaker, because no legal entity is bound. **[LAWYER]**
2. **Ownership statement:** the scroll is lent (השאלה), not given, sold or dedicated (הקדש). It stays in the owner's full ownership. Describe it precisely (sofer, size, certificate number) and attach photos.
3. **Removal and return:** the owner may take it back on a set notice period (e.g., 30 days) for any reason. The synagogue may not move, lend, sell or pledge it, except for repairs with consent.
4. **Family use:** the right to borrow it for family events (bar mitzvah, wedding, yahrzeit, a minyan in a house of mourning) with notice.
5. **Care:** storage in the ark, periodic בדיקה (e.g., every few years) and who pays; who pays repairs from ordinary wear vs. damage (the soferstam template's one-month repair rule).
6. **Insurance and liability:** who insures against fire, theft and water damage, for what value, and who is beneficiary (the owner). Liability for negligence. This matters given the din.org.il note that a synagogue may otherwise be exempt for theft.
7. **Dedication items:** the case or mantle, its inscription, and whether those also belong to the family.
8. **Events that end the loan:**
   - The synagogue **closes, merges, moves, changes nusach**, or the amuta is dissolved or loses its building.
   - The family **moves**.
   - A dispute arises.

   In each case: automatic return to the owner within X days, at whose cost, and who holds the scroll in the meantime. (psakim 461 supports the owner's right to move it; the sources found don't address closure directly, so write it in.)
9. **Dispute forum:** a named beit din (or agreed dayan) as arbitrator under a signed arbitration agreement (שטר בוררות), so it is enforceable in civil courts. **[LAWYER]**
10. **Kinyan:** a halachic act of acquisition (קניין סודר) witnessed when signing, plus civil signatures. **[RAV]**

**Will clause:** the father's will should name the scroll (with its description and the loan agreement's date) and say who inherits it or who controls it (e.g., all children jointly, or a named child as custodian). It should also say whether heirs may move or sell it. **[LAWYER]** for will formalities; **[RAV]** on whether a halachic will is needed alongside the civil one.

**Campaign page wording (to avoid misleading donors)**
- Say plainly: "ספר התורה ייכתב עבור [האב] ויישאר **בבעלות המשפחה**. לאחר הכנסתו הוא יושאל לבית כנסת במסגרת הסכם השאלה כתוב. הספר **אינו נתרם לבית הכנסת**, והתרומות אינן תרומה לבית כנסת או לעמותה ואינן מזכות בקבלה לפי סעיף 46."
- Say the synagogue **has not yet been chosen**, and promise to announce it with its consent. **Don't use a synagogue's name or logo** as if it were the beneficiary. Once one is chosen, mention it only as the borrower, with permission.
- Explain the donor's role per the rav's answer on partnership (section 6): either "a full gift to the family for writing the scroll", or a defined partnership.
- Explain where the scroll goes if the synagogue closes or the family moves ("it will be moved to another synagogue at the family's discretion"). This removes a surprise that could later be seen as misleading.
- Avoid phrases like "ספר תורה לקהילה", "ספר תורה לבית הכנסת" or "הקדשת ספר תורה". In ordinary usage they imply public or hekdesh ownership, which would contradict the family-owned model.
- Why it matters legally: the platform terms require accurate, complete, non-misleading descriptions of the campaign and the use of funds. — [LIVE] [IsraelGives ToS §6.1](https://www.israeltoremet.org/terms_of_service); [Givechak terms](https://givechak.co.il/terms). Saying "for a synagogue" while keeping private ownership is the kind of gap that invites complaints. Since there are no tax receipts, there is no section 46 problem, provided **no amuta** (the synagogue's or another) issues receipts for this money.

### Gaps
- No ruling was found that directly decides what happens to a **lent** scroll when the synagogue **closes or moves**. Only the general owner's-right principle (psakim 461) was found, so the agreement must cover it.
- Full texts of the Din Torah, Unisyn and Toraland templates were not read this session (hosts not reachable; snippets only).
- No source on how enforceable such agreements are in Israeli civil courts when the borrower is an unincorporated congregation without an amuta. **[LAWYER]**

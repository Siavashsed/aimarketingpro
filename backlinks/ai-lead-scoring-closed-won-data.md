# Backlink content - Your Lead Score Is Guessing. Train It on Closed Deals Instead
**URL:** https://siavashsed.github.io/aimarketingpro/ai-lead-scoring-closed-won-data/
**Generated:** 2026-12-21

---

## REDDIT
**Post to:** r/marketing, r/PPC, r/b2bmarketing
**Title:** Our lead score said 4,100 leads a quarter were qualified, sales accepted 9%. What actually fixed it?

I audited a B2B software account spending about $85k a month on Google and LinkedIn. Marketing was sending roughly 4,100 "qualified" leads a quarter and sales accepted 9% of them. Everyone was frustrated, and nobody could say why.

The problem was the score. It was built on activity: form fills, email opens, pricing page visits, whitepaper downloads. Those are signals of curiosity, not buying intent. We were effectively optimizing for people who like clicking things.

What changed things was retraining the model on closed-won data instead. We pulled every deal that actually paid, looked at what those accounts had in common before they converted (company size, role, how they entered, which sequence of touches preceded the demo request), and scored new leads against that profile. We also fed the closed-lost and never-answered leads in as negatives, which most teams skip.

Two things surprised me. First, several "high engagement" behaviors had almost no correlation with revenue. Second, the CRM data was messier than expected, so a chunk of the work was just cleaning up how deal outcomes were recorded.

Curious how others handle this. Do you train on closed-won, or still on engagement points? And how do you deal with the small sample size when deals are rare?

Full breakdown here: https://siavashsed.github.io/aimarketingpro/ai-lead-scoring-closed-won-data/

---

## LINKEDIN
**Hook:** Marketing called 4,100 leads qualified. Sales accepted 9%. The score was the problem.

In March 2024 I audited a B2B software account spending about $85,000 a month across Google and LinkedIn. The lead score behind those 4,100 quarterly "qualified" leads rewarded clicks, opens, and downloads.

That's the backwards part. Most teams train scoring on engagement, because engagement is easy to measure. But engagement only tells you who was curious. It doesn't tell you who paid.

The fix was to retrain the model on closed-won deals. Start from the revenue, work backward to what those buyers had in common, and score every new lead against that pattern. Include the lost and ghosted deals as negative examples so the model learns what a bad fit looks like.

When the score reflects who actually pays you, sales trust it, and the budget follows the leads that close.

Read the full analysis → https://siavashsed.github.io/aimarketingpro/ai-lead-scoring-closed-won-data/

#AILeadScoring #B2BMarketing #PerformanceMarketing #RevOps #MarketingAnalytics

---

## QUORA
**Answer this question:** Why does my marketing team's lead score send sales so many unqualified leads, and how can AI lead scoring fix it?

This is one of the most common problems I see as a performance marketing consultant, and it almost always comes down to what the score was trained on.

Most lead scoring models are built on engagement: a point for opening an email, a few for downloading a guide, more for visiting the pricing page. It feels logical, but those actions measure interest, not buying intent. Plenty of students, researchers, competitors, and tire-kickers score very high on engagement and will never become customers.

I saw this clearly in an audit of a B2B software account spending about $85,000 a month. Marketing was passing along roughly 4,100 "qualified" leads per quarter, and sales accepted only 9%. Sales had stopped trusting the score entirely, which is the real cost: once reps ignore it, even the good leads get slow follow-up.

The fix is to train the model on outcomes instead of activity. Here is the practical approach:

1. Export your closed-won deals and look at what those buyers had in common before converting: firmographics, job role, source, and the sequence of touches.
2. Include closed-lost and unresponsive leads as negative examples. A model that only sees winners can't learn what a poor fit looks like.
3. Clean your CRM outcome fields first. If deal stages and loss reasons are inconsistent, the model learns noise.
4. Score new leads against the closed-won pattern, then check the results with sales every month and retrain as your market shifts.
5. Watch the sample size. If you close few deals, use broader account-level patterns or a simpler model rather than overfitting.

The goal is a score that predicts revenue, not clicks. I wrote up the full process with the numbers here if you want more detail: https://siavashsed.github.io/aimarketingpro/ai-lead-scoring-closed-won-data/

— Jordan Cole

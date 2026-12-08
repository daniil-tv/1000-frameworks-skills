# Gabor–Granger Pricing Method

The method is related to the work of economists Andre Gabor and Clive Granger, including Price Sensitivity of the Consumer (1964), which is used in product launches and price revisions. The survey results reflect stated intentions; sales forecasts require a test of real behavior.

## When to apply the method



Gabor-Granger is suitable when the offer is already defined and you need to compare specific prices: choose the cost of a new tariff, assess the risk of a price increase or determine the levels for an experiment. If buyers do not yet understand the value of the product, first research their tasks and test the concept.



If you have to choose the characteristics, configuration and prices of several products at the same time, consider conjoint analysis – the study of the choice between offers with different properties and prices.

## How to conduct research



### Identify solution and audience



Write down a goal: for example, select a monthly subscription price for new customers based on margin revenue; define the market, currency, sales channel, period of purchase, criteria for selecting respondents and the necessary accuracy of estimates; sample size depends on the accuracy required and the number of segments compared.



### Prepare a product and price grid



Describe the product as the customer sees it: composition, result of use, restrictions, terms of payment and mandatory payments. Pick a few realistic prices. Lower and upper limits should allow you to observe the change in willingness to buy; specify them in the pilot. Do not show the recommended price as a guide if it is not in the scenario being studied.



### Prepare a questionnaire



Example of a question: "Imagine that you have to choose a service to manage your family budget in the next month. Subscription includes automatic import of transactions and expense reports. Would you buy it for 500  ⁇  per month?"



In the adaptive version, a higher price is charged after consent, a lower price is charged after refusal. For example, in a grid of 300, 400, 500, 600 and 700  ⁇  and a start with 500  ⁇ , consent leads to a question of 600  ⁇ , and a rejection of 600  ⁇  sets a boundary between 500 and 600  ⁇ . The algorithm must determine the answers on all levels or leave unknown values explicitly marked.



There are also versions with a successive presentation of all prices or a buying probability scale. If you use a scale, determine in advance which answers are considered positive. Do not treat the categories of the scale as numerical probabilities without calibration.



### Conduct a survey



First, check the questionnaire in a small group: do participants understand the product, currency and payment period, then collect the responses of the target sample, save the respondent ID, segment, starting price, presented prices, answers and omissions.



### Calculate the curve of the declared demand



Assuming that the willingness to buy does not increase with the price, the maximum accepted price forms an observable threshold within the grid. If a person agrees to 500  ⁇  and refuses 600  ⁇ , the lower prices are accepted only within this assumption. The rejection of all prices is counted as zero willingness to buy in the studied range. The consent to the upper price does not reveal the exact maximum willingness to pay.



Proportion willing to buy D(p) = n(p)/N, where n(p) is the number of bidders willing to buy at p, and N is the number of bidders with an analysable response, including those who declined all bids. For incomplete data, explicitly state the calculation base at each level. For weighted sampling, use the appropriate weights.



Make a graph: horizontally, vertically, the proportion of people who are willing to buy. If you give up a low price in a full survey but accept a high price, check your understanding of the question and the possible quality signal. Don't correct those answers silently. If necessary, revise the protocol or use a monotonous model describing assumptions.



### Calculate conditional revenue and marginal income



Contingent revenue per potential buyer R(p) = p × D(p). If variable selling costs c are known, the conditional margin M(p) = (p − c) × D(p). Formulas assume one purchase per agreed participant, the same coverage and comparable terms at each price.



An absolute forecast requires estimating the number of available customers and calibrating intentions by actual conversion, with margin income not equal to net profit: fixed costs, taxes, and other costs accounted for separately.



### Select prices for market inspection



Compare revenue and margin maximums, minimum margins, positioning and business constraints. If you get the best results at the top or bottom of the grid, look at neighboring levels. If you get close estimates, compare a few prices instead of declaring the winner for the minimum difference.

## How to check the quality of the results



In the report, save the questionnaire, the selection rules, the sample size and structure, the price grid, the presentation algorithm, the failure and omission rates, the initial answers and formulas. For the shares, specify the uncertainty intervals if the sample design allows them to be evaluated. When comparing prices for the responses of the same people, take into account the dependence of observations; for example, use a bootstrap for respondents, taking into account the design of the sample.



Check the differences between the segments and the starting prices. If the sample is not representative, the statistical interval does not eliminate the selection bias. Record the solution, the conditions of the next experiment and the criteria for its success.

## Limitations and common mistakes



Hypothetical bias: A person may overestimate their willingness to pay when they are not spending their own money. A meta-analysis by Schmidt and Bijmolt (2020) found a discrepancy between hypothetical and real willingness to pay in consumer product studies [4] The universal conversion rate for Gabor–Granger does not follow from this.



Consistency effect: The participant can take the first price tag as a guide or try to guess the purpose of the survey. The random start and the pilot help diagnose the problem; monodic design, where each participant sees only one price, avoids re-presenting prices to one person.



No competitive choice: A response to an individual offer does not indicate how many buyers a competitor will capture when their price changes; it requires data on the choice between alternatives or market experiments.



The conditional curve is not automatically the actual demand curve, and the maximum is the proven market price, and do not extrapolate the results beyond the tested prices without a valid model.

## How the method differs from other price studies



Van Westendorp PSM (Price Sensitivity Meter) studies the perception of price thresholds: too cheap, profitable, expensive and too expensive. It helps to investigate the range of acceptable prices. Gabor-Granger assesses the intention to buy at pre-selected prices. These methods can be used sequentially: first specify the range, then investigate specific levels.



Conjoint analysis examines trade-offs between price, characteristics and alternative offers. Monodic price surveys assign participants to individual price conditions. Market A/B test compares actual behavior at different prices and requires control of conditions, sufficient observation and compliance with applicable rules.

## Sources

- [Gabor, A.; Granger, C. W. J. Price Sensitivity of the Consumer (1964)](https://doi.org/10.1080/00218499.1964.12519754)
- [Qualtrics. Pricing Study (Gabor Granger), Research protocol and results](https://www.qualtrics.com/support/common-use-case/xm-solutions/pricing-study-gabor-granger/)
- [Sawtooth Software: Gabor-Granger Pricing Method, Revenue Calculation, and Cost Accounting](https://sawtoothsoftware.com/resources/blog/posts/gabor-granger-pricing-method)
- [Schmidt, J.; Bijmolt, T. H. A. Accurately measuring willingness to pay for consumer goods: a meta-analysis of the hypothetical bias (2020)](https://link.springer.com/article/10.1007/s11747-019-00666-6)
- [A model for the effects of psychological pricing in Gabor–Granger price studies (1998)](https://www.sciencedirect.com/science/article/abs/pii/S0167487098000063)
- [SurveyMonkey. Gabor-Granger Pricing Method Strategy & Guide](https://www.surveymonkey.com/learn/gabor-granger/)
- [QuestionPro. Gabor-Granger Pricing Method](https://cdn.questionpro.com/help/gabor-granger.html)
- [Sawtooth Software: Price Sensitivity: What is it & How to Reveal Untapped Profits](https://info.sawtoothsoftware.com/resources/blog/posts/pricing-sensitivity-reveals-untapped-profits)

# What Makes Vintage Baseball Cards Valuable?

## Introduction

Vintage baseball cards are interesting because two cards that are around the same age can be worth completely different amounts of money. Even two copies of the exact same card can sell for very different prices depending on their condition. Some cards are worth a few thousand dollars while others can sell for hundreds of thousands. I wanted to look at some actual numbers to better understand these differences instead of just assuming that older or better looking cards are always worth more.

For this project I focused on three well known vintage baseball cards. These were the T206 Ty Cobb red portrait, the 1933 Goudey Babe Ruth #181 and the 1952 Topps Mickey Mantle #311. All three players are well known and are in the Hall of Fame. The cards are from different sets and time periods, which makes them interesting to compare. I used a dataset of reported auction prices and made three graphs in Power BI. I also made a Python notebook so that the analysis can be repeated using the same data.

I mainly wanted to see if the prices matched what I thought going into this. I expected condition to have a pretty strong connection with price. I was less sure about age because there are a lot of newer vintage cards that collectors seem to be willing to pay more for than older cards. I also wanted to see how large the price differences were between the three cards overall.

## Research questions

My first research question was how card condition relates to market value. I wanted to compare the prices of the same card in different PSA grades. This was the most important question to me because comparing the same card in different grades keeps the player and set the same. Its a better comparison than looking at two completely different cards and assuming the price difference is because of condition.

My second question was whether older baseball cards are more valuable. I compared the age of each of the three cards to its median sale price. I wanted to see if there was a clear pattern where the older cards sold for more money or if the results showed something different.

My third question was how the prices differed between the three players. This was more of a comparison of the three specific cards than a study of player popularity. It would take a lot more data to figure out how much popularity affects price by itself.

The audience for this project is people who collect, buy or sell vintage baseball cards. Someone looking to buy a card might want to understand how much more they would have to spend to get a higher grade. A seller might want to know why looking at only one past sale can be misleading. The project could also be interesting to people who are just getting into collecting and want to understand some of the factors that go into card prices.

## Where the data came from

The intended source for the project was PSA Auction Prices Realized (https://www.psacard.com/auctionprices). PSA provides historical auction information for graded cards. I used the expanded CSV file prepared for the project, which contains 141 reported sale records. There are 41 records for Ty Cobb, 48 for Babe Ruth and 52 for Mickey Mantle.

The CSV was assembled with AI assistance from reported historical sales. An important limitation is that the individual records have not been independently checked against the original auction listings. The file doesnt contain auction dates or individual listing links, so it is not possible to establish the full history of each record from the CSV alone. The results in this report describe the contents of that file and should be treated as preliminary rather than a verified account of the entire market.

The dataset contains seven columns: Player, Year, Set, PSA Grade, Sale Price, Card Age and Hall of Fame. Each row represents a reported sale, rather than a different type of baseball card. This is important because having 141 rows doesnt mean I studied 141 different cards. I studied three card types with multiple reported transactions for each one.

Card age is calculated by subtracting the release year from 2026. The T206 set was issued from 1909 to 1911, but the dataset uses 1909 as the starting year. That makes the Cobb card 117 years old for this project. The Ruth card is 93 years old and the Mantle card is 74 years old. These ages are based on the current reference year, not the year when each sale happened.

PSA grade is the numeric condition rating recorded in the data. Some of the grades are whole numbers and others are half grades. Sale price is measured in US dollars. The Hall of Fame column is the same for all three players, so I didnt use it to make a separate comparison. There would need to be non-Hall of Fame players in the dataset for that column to be useful in this way.

## What I did

I used Power BI to make the original graphs because it makes it fairly easy to group data and change how numbers are displayed. I also used pandas and matplotlib in the Jupyter notebook included in the repository. The notebook loads the CSV directly, calculates the number of records and median prices, and makes the three graphs. This means someone else can use the same file and reproduce the calculations without having to manually enter the prices again.

I decided to use the median instead of the average for the main comparisons. The median is the middle value when the prices are put in order. If there are an even number of records, it is the average of the two middle values. I thought this made more sense for card prices because a few very expensive sales can have a large effect on the average. The median doesnt remove all problems with the data, but it makes the overall comparisons less sensitive to extreme values.

For the first graph I grouped the records by player and PSA grade and calculated the median sale price for each group. I used a line chart with a different line for each player. I also used a logarithmic price scale because the prices cover such a large range. On this scale equal distances represent equal ratios rather than equal dollar differences. This makes it easier to see the lower priced cards without losing the higher priced ones at the top of the graph.

For the second graph I used a scatter chart with card age on the horizontal axis and median sale price on the vertical axis. There are only three points because there are only three different card types in the project. For the third graph I used a bar chart to compare the overall median price of each card. The second and third graphs use the same overall medians but present them in different ways.

I didnt run a statistical significance test or fit a model to estimate the seperate effects of age and condition. I mostly just looked at the patterns in the data. I wanted to identify patterns in the sample rather than make claims that apply to every vintage baseball card.

## Graph 1 - Condition and price

The first graph showed that higher PSA grades generally had higher median prices. I noticed this the most for the Babe Ruth and Mickey Mantle cards. For Ruth, the median price in PSA 1 was $5,925. In PSA 3 it was $13,881.50 and in PSA 6 it was $38,790. The median for PSA 8 was $268,736. The dataset also contains a PSA 9 record of $1,272,000. That last number is based on only one record, so it should not be treated as a reliable estimate of what every PSA 9 copy would sell for.

The Mantle card showed a similar general pattern. Its median price in PSA 1 was $27,600, compared to $65,400 in PSA 3 and $153,100 in PSA 6. The PSA 7 median was $291,000. There was also one PSA 7.5 record of $705,000. The line was not perfectly increasing at every grade. For example, the median in PSA 5.5 was lower than in PSA 5. This shows why it is important to look at the number of records behind each point rather than assuming the line represents a fixed price guide.

The Cobb card was less consistent. Its median increased from $1,400 in PSA 1 to $9,150 in PSA 4. However, the median in PSA 6 was only $3,555. The PSA 7 value was $30,100, while the PSA 8 median was $19,904. I cant really tell from the data why this happened. Differences in auction dates, card appearance or other details could be involved. Errors in the collected records are also possible. The results should not be interpreted as proof that a PSA 6 Cobb is normally worth less than a PSA 4.

One of the useful parts of this graph is that it compares the same grade across the three cards. Mantle had a higher median than the other two at each grade where all three had observations. For example, in PSA 3 the medians were $65,400 for Mantle, $13,881.50 for Ruth and $5,450 for Cobb. Even though all three cards had the same numeric grade in this comparison, there was still a large difference in price. Condition clearly is not the only thing that matters.

## Graph 2 - Age and price

The second graph was somewhat different from what someone might expect if they assumed older cards were always worth more. The oldest card in the dataset, the Ty Cobb card, had the lowest overall median sale price at $5,079. The Babe Ruth card was in the middle in both age and median price, at 93 years and $12,876.50. The Mickey Mantle card was the newest of the three and had the highest median price at $50,333.

There is a downward pattern in the scatter chart as card age increases. However, I dont think its fair to say that baseball cards become less valuable as they get older. The chart compares three different cards, not the same card as it ages over time. Each card has a different player, set, history and distribution of grades. There is no way to separate those differences from age using only these three points.

What the graph does show is that age alone is not enough to explain the prices in this particular dataset. A collector cannot assume that a card from 1909 must be worth more than one from 1952 just because it is older. To study age more closely I would need more cards from different years and preferably compare cards in similar grades. It would also help to include cards of the same player from different sets.

## Graph 3 - Price by player

The third graph makes the overall differences in price easier to see. The Mantle card had a median of about $50.3K, Ruth had a median of about $12.9K and Cobb had a median of about $5.1K. The Mantle median was almost four times the Ruth median and almost ten times the Cobb median. These differences are large even though all three players are well known.

I think this is useful because it shows how much the specific card matters. However, this graph doesnt measure the popularity of each player directly. I didnt collect information about collector demand, search activity or the number of people bidding on each card. Also, the overall medians include different mixes of grades. A card with more high grade records could have a higher overall median partly because of the condition of the copies included.

Something else I noticed was that the most expensive individual record in the dataset was a Babe Ruth card, even though Mantle had the highest overall median. This is an example of how the answer can change depending on which measure of price is used. The highest price tells us about one record, while the median gives us an idea of the middle of the recorded prices. Neither number by itself tells us everything about the market.

## Problems with the data and what I would change

The biggest limitation of this project is the number of different cards studied. Although there are 141 records, they all come from three card types. Its hard to say this applies to all vintage cards when I only looked at three. Adding common players and other Hall of Famers from the same sets would make the research more useful. It would also allow me to compare cards from the same year and grade while changing the player.

Another issue is the uneven number of records for different grades. For example, there are twelve Cobb records in PSA 3 but only one in PSA 7. A median based on one record is just that one price. Its much more sensitive to the circumstances of a particular sale than a median based on many records. In future graphs Id like to show the number of sales next to each median so that this is easier to see.

There are also factors that are not included in the dataset. Two cards with the same PSA grade can have different eye appeal, such as centering or the appearance of the image. Scarcity can matter as well. The population of a particular card in a certain grade could be useful information, but I didnt collect population data for this project. Auction venue, buyer fees and market conditions could also influence the reported prices.

Not having the sale dates is also a problem. Card prices can change over time, and comparing transactions from different years without accounting for market changes can be misleading. I didnt adjust prices for inflation or restrict the records to a specific period. In a future version I would collect the auction date, auction house and a direct link for each sale. I would check the prices and grades against those links, look for duplicate transactions and make sure the prices were reported on the same way.

Another issue is that the source of each sale needs to be checked before the results can be used for actual buying or selling decisions. A collection script or a documented list of original auction records would make the project easier to verify. The notebook reproduces the calculations from the CSV, but reproducing calculations is not the same as verifying the original data. Just because the code works doesnt mean the original numbers are right.

## Conclusion

Overall the results were pretty much what I expected. Higher PSA grades were generally associated with higher prices, especially for Ruth and Mantle. There were some exceptions, mostly in the Cobb data, which shows that grade is not the only factor involved. The oldest card had the lowest overall median price, while the newest card had the highest. This was a useful example of why age alone does not explain card value.

I also learned why the way data is grouped and displayed matters. Using a median instead of an average and using a logarithmic scale made the condition graph easier to understand. Comparing prices within the same card was more informative about condition than comparing the overall prices of three different cards.

If I continued this project, I would focus on collecting more verified records from a wider range of cards. I would also include sale dates and population information. For now, the results give a preliminary look at how condition, age and the specific card relate to the prices in the dataset, rather than a complete explanation of the vintage baseball card market.

## Source

PSA Auction Prices Realized: https://www.psacard.com/auctionprices

Project data and reproducible analysis: `baseball_cards_expanded.csv` and `analysis.ipynb` in this repository. Individual auction records have not been independently verified.

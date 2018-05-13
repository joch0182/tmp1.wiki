

#### Summary

- Benchmark: VWAP price



#### Basic Strategy


Example of a simple Smart Order Routing strategy:

Initial Order Book:


| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
|                 | 100@21.5 |         | 200@21.5 |         | 300@21.6 |

1) An SOR Buy Day order for 1000@21.5 comes;

2) Aggressive child to grab opportunity on preferable venue created: Buy IOC 100@21.5;

3) Aggressive child to grab opportunity on Venue 1 created: Buy IOC 200@21.5;

4) The remaining part placed passive to the Preferred venue:

| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
| 700@21.5        |  |         | 200@21.5 |         | 300@21.6 |

{| class="wikitable" style="text-align:center"
! colspan="2" |Preferred venue
! colspan="2" |Venue 1
! colspan="2" |Venue 2
|-
|Buy 
|Sell
|Buy
|Sell
|Buy
|Sell 
|-
|style="width:70px" | 700@21.5
|style="width:70px" |
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 
|style="width:70px" | 300@21.6
|}

5)New liquidity on Venue 2 appears: Sell 150@21.4:

| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
| 700@21.5        |  |         | 200@21.5 |         | 150@21.4 |
|       |  |         | 200@21.5 |         | 300@21.6 |


{| class="wikitable" style="text-align:center"
! colspan="2" |Preferred venue
! colspan="2" |Venue 1
! colspan="2" |Venue 2
|-
|Buy 
|Sell
|Buy
|Sell
|Buy
|Sell 
|-
|style="width:70px" | 700@21.5
|style="width:70px" |
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 
|style="width:70px" | 150@21.4
|-
|style="width:70px" | 
|style="width:70px" |
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 
|style="width:70px" | 300@21.6
|}

6)The algo "sweeps" from Preferred venue to grab the opportunity on Venue 2: Buy 150@21.4 IOC 

| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
| 550@21.5        |  |         |  |         | 300@21.6 |

{| class="wikitable" style="text-align:center"
! colspan="2" |Preferred venue
! colspan="2" |Venue 1
! colspan="2" |Venue 2
|-
|Buy 
|Sell
|Buy
|Sell
|Buy
|Sell 
|-
|style="width:70px" | 550@21.5
|style="width:70px" |
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 
|style="width:70px" | 300@21.6
|}

7)New liquidity on Venue 1 appears: Sell 600@21.5:


| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
| 550@21.5        |  |         | 600@21.5 |         | 300@21.6 |

{| class="wikitable" style="text-align:center"
! colspan="2" |Preferred venue
! colspan="2" |Venue 1
! colspan="2" |Venue 2
|-
|Buy 
|Sell
|Buy
|Sell
|Buy
|Sell 
|-
|style="width:70px" | 550@21.5
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 600@21.5
|style="width:70px" | 
|style="width:70px" | 300@21.6
|}

8)The algo "sweeps" from the Preferred venue to grab the opportunity on Venue 1: Buy 550@21.5 IOC

9)The trade happens, the algo terminates because all the intended shares were executed:


| Preferred venue |          | Venue 1 |          | Venue 2 |          |
|-----------------|----------|---------|----------|---------|----------|
| Buy             | Sell     | Buy     | Sell     | Buy     | Sell     |
|         |  |         | 50@21.5 |         | 300@21.6 |


{| class="wikitable" style="text-align:center"
! colspan="2" |Preferred venue
! colspan="2" |Venue 1
! colspan="2" |Venue 2
|-
|Buy 
|Sell
|Buy
|Sell
|Buy
|Sell 
|-
|style="width:70px" | 
|style="width:70px" |
|style="width:70px" |
|style="width:70px" | 50@21.5
|style="width:70px" | 
|style="width:70px" | 300@21.6

|}

More generally, smart order routing algorithms focus on optimizing a tradeoff between execution cost and execution time.<ref name="contkukanov" />
 

June 9, 2025
I restarted the trading algorithm to better understand its behavior with a much smaller number of variables, this time in Python with minimal boilerplate so I can iterate on ideas without getting bogged down with maintaining various classes and interfaces. So far I have a base implementation with no concept of money. All trade is based on supply and demand, where supply is everything produced and demand is based on max inventory - current inventory. Everyone is honest and bid only what will fill their inventory. Supply is distributed proportionally and prioritized based on demand in integer units. So when demand > supply, as is usually the case so far, the most needy gets it first. 

So far so good. Population and inventory explodes with time as new pop takes up trades that produce the most demanded good.
<img width="925" alt="Screenshot 2025-05-31 at 9 53 21 AM" src="https://github.com/user-attachments/assets/793ac359-ba8d-415e-a213-3c151d4e0c8c" />

But agents age so at some point they die off. This slows population growth but they will still explode after 1000 rounds.
<img width="931" alt="Screenshot 2025-06-07 at 10 46 51 PM" src="https://github.com/user-attachments/assets/f0e2e284-2c14-4ccb-a491-835a873852f3" />

I added a maximum food production limit, because at some point we run out of land. But this combined with flooring the production numbers resulted in total production halving after the number of farmers cross a certain threshold. While this created an issue where non farmers died off and then farmers started dying off, I liked the boom and bust cycles which I'll pursue next.
<img width="897" alt="Screenshot 2025-06-09 at 2 06 33 PM" src="https://github.com/user-attachments/assets/42b5a6fb-f24d-446f-9070-e7c26f72b426" />

After I removed the artificial production cut off, the population cliffs disappeared.
<img width="905" alt="Screenshot 2025-06-09 at 3 07 48 PM" src="https://github.com/user-attachments/assets/570250da-f8a0-4cf0-99b4-e5461f9b33a4" />


# Building an Automated Stock Trading System
  
  I built a system that researches a stock-investing strategy, tests whether it actually works, and then places the
  trades automatically through my brokerage account. The goal was to take a simple, rules-based idea for picking stocks,
  prove it held up on decades of historical data, and then run it for real with a small amount of my own money.

  What it does

  In plain terms: once a month the system looks at a large set of US stocks, ranks them by a set of rules, picks a
  basket of the strongest ones, and buys them in equal amounts. It also checks the overall market trend and steps aside
  into safer holdings when conditions look bad. The next month it sells the names that dropped out of the list, keeps
  the ones that stayed, and puts the freed-up cash into the new entrants. It is meant to run on autopilot with me just
  reviewing and approving before anything is bought.

  How I built it

  I used Claude Code, an AI coding assistant, as my main tool for writing and debugging the software. I would describe
  what I wanted in plain English, it would write the code, and we would test it together and fix what broke. I also
  worked with several external data and brokerage APIs: one to pull historical financial data for the backtests, and my
  broker's web API to actually read my account balance and place orders.

  A big part of the work was not the strategy itself but the plumbing around it: getting a reliable connection to the
  broker, handling fractional shares so a small account can still buy expensive stocks in the right proportions, and
  building safety checks so the system can never accidentally place a huge or nonsensical order. Before any real trade,
  the software requires me to type a confirmation phrase by hand.

  What I learned, including where the AI got things wrong

  The most important lesson was that I cannot just trust what the AI tells me. It is fast and confident, and confidently
  wrong sometimes, so I had to verify everything.

  A few concrete examples:

  The AI first told me to use a particular account type at my broker to get cheaper trading. That advice was simply
  wrong for where I live, it only applies to US residents. I caught it because the recommendation did not match what I
  was seeing in my own account, and we corrected course.

  In the research stage, I had to be very careful about a subtle trap where a backtest looks amazing only because it
  accidentally peeked at future information it would not have had in real life. Early results that seemed too good to be
  true usually were, and the honest answer after proper testing was often much more modest. I learned to expect the AI
  to produce an impressive looking result and then to deliberately try to break it before believing it.

  There was also a stretch where the system kept failing to connect to the broker for reasons that were not obvious. We
  worked through it methodically, ruling out one cause at a time, and documented what we tried so I would not have to
  rediscover it later.

  Finally, the most useful real-world lesson came from the smallest detail. When I tried to fund the account and place a
  tiny test trade, it silently failed. After digging in, I found the real cause was a minimum balance rule at the
  broker that blocks small accounts from converting currency or trading the way I wanted. None of the code was broken.
  The constraint was just a real-world rule that no amount of clever programming gets around. It was a good reminder
  that a working system on my screen is not the same as a working system in the real world, and that the boring
  operational details matter as much as the logic.

  What I took away

  I came out of this much more comfortable turning a vague idea into working software, wiring together outside data
  sources and APIs, and being skeptical of results, both mine and the AI's. I also learned to treat the AI as a very
  capable assistant that still needs a human checking its work, especially when real money and real-world rules are
  involved.

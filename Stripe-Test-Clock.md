When developing applications that integrate with the Stripe system you may find it useful to use the Stripe Test Clock. This allows you to simulate actions in the past and go through a period of time to see how the application acts, for example if you want to see if you get webhook calls or not.

## Lesson 1 - Test Clocks have customer limits

If you're planning on creating lots of customers to see how they all interact and how your system would handle that. You will run into the issue that Stripe will only allow you to assign *3* customers to a test clock.

Therefore for larger simulations and data creation you must use multiple test clocks and advance them separately.

**TL;DR - You can only assign 3 customers to a test clock. If you want to handle more you must use multiple test clocks concurrently.**

## Lesson 2 - Test clocks advancement is not instant.

While you're using the test clocks you may want to advance the clock and carry on other activities on the API that are related to that test clock. That will not work because the test clock will be advancing.

This means that when you advance the test clock you must wait for it to be advanced. It's advised that you check the stats of the test clock every 2-3 seconds to see if it's finished advancing. Once it has you can continue using the API for that simulation.

**TL;DR; The test clock advancement is not instant. You must wait for the status of the test clock to no longer be advancing to do further calls.**

## Lesson 3 - You can only advance in increments of a maximum 2-months or 2-years.

## Lesson 4 - The payments ignore the test clock
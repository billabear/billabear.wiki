When developing applications that integrate with the Stripe system you may find it useful to use the Stripe Test Clock. This allows you to simulate actions in the past and go through a period of time to see how the application acts, for example if you want to see if you get webhook calls or not.

## Lesson 1 - Test Clocks have customer limits

If you're planning on creating lots of customers to see how they all interact and how your system would handle that. You will run into the issue that Stripe will only allow you to assign *3* customers to a test clock.

Therefore for larger simulations and data creation you must use multiple test clocks and advance them separately.

**TL;DR - You can only assign 3 customers to a test clock. If you want to handle more you must use multiple test clocks concurrently.**

## Lesson 2 - Test clocks advancement is not instant.

While you're using the test clocks you may want to advance the clock and carry on other activities on the API that are related to that test clock. That will not work because the test clock will be advancing.

This means that when you advance the test clock you must wait for it to be advanced. It's advised that you check the stats of the test clock every 2-3 seconds to see if it's finished advancing. Once it has you can continue using the API for that simulation.

**TL;DR; The test clock advancement is not instant. You must wait for the status of the test clock to no longer be advancing to do further calls.**

## Lesson 3 - You can only advance in increments of a maximum 2 intervals.

You can only advance the time clock a maximum of two intervals. So if you've got monthly subscriptions attached to the test clock you can only advance it a maximum of 2 months. If you've got weekly subscriptions it's 2 weeks and so on.

So if you're wanting to do multiple years of a monthly subscription you need to loop through your calls to the advance test clock.

**TL;DR; You have to loop through calls to advance the test clock if you're wanting to simulate large periods of time.**

## Lesson 4 - The payments ignore the test clock

If you're wanting to create a history of payments to simulate what a real company's payment history would look like that is not possible. Since the payments will ignore the test clock. It's not possible to charge a card using the test clock and any payments created because of advancing the test clock will be assigned to the real-time of creation and not the simulated time.

It is possible to work around this and to use the date of the invoice the payment is attached to. However, your stripe dashboard will look invalid and any attempt to use the payment data will fail.

**TL;DR; - The payments created because of the time clock simulation will appear up for the real-time you created them and not the simulated time you created them.**

## Lesson 5 - The customers will not appear on the customer API list

Customers created with the time clock will not appear in the customer API list while payments and other artefacts will.

Upon completion of the time clock the customer will be deleted and so will all the other data, except for payments which as we know ignores the test clock.

**TL;DR; Data created with a test clock are not API friendly and will not appear in any API response and will be deleted upon completion of the time clock.**

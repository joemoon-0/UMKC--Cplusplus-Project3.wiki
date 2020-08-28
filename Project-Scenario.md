Welcome to the UMKC--Cplusplus-Project3 wiki!

The program description is as follows:

For this program we’ll be doing a discrete-time simulation. What this means is that for purposes of the simulation, time advances in separate discrete ‘ticks;’ in this case, each tick represents one minute. The basic pattern is simple: At each tick of the clock, we deal with any events that happen during that tick—in this case, arrival of new jobs and completion of old jobs for a print shop. These events are considered to happen ‘all at once,’ because all we’re interested in is the state of things at the end of the tick compared to the beginning. If one job arriving and another being completed both happen during the same clock tick, we don’t worry about whether one of them arrived 30 seconds before the other or which one was ‘really’ first, as long as both happened during the same tick. We just compare the state of things after the tick with the state of things before it.
<br/><br/>
A university print shop has a high-speed high-quality printer, capable of 150 pages per minute, along with stapling, binding, and various other features. Jobs arrive at random, either submitted online or from walk-in customers. Under most circumstances the staff can keep up with demand, but at other times jobs arrive faster than they can be processed and a backlog results. We’re going to look at various strategies for managing the backlog.
<br/><br/>
While queuing theory is a large field of study within computer science, we’re going to compare 3 simple strategies:
<br/>
•First-in, first out (FIFO), otherwise known as first-come, first-served. Jobs are handled in the order of arrival, regardless of size or category.
<br/>
•Shortest-job first (SJF). In this strategy, when we’re able to start a new job, we look at all jobs that are waiting and select the smallest. You’ve seen this at the checkout line of the grocery store, where someone with a full cart lets someone with just a few items go ahead of them.
<br/>
•A multi-level priority queue. Each job is classified on arrival as coming from either Administration, Faculty, or a Student. Each classification has its own FIFO queue. Administration jobs are handled first; if there are no Administration jobs pending, then the next Faculty job is selected; if there are no Administration or Faculty jobs pending, Student jobs are handled. (This option was included at the suggestion of several members of the Administration. Oddly, students were not consulted.)
<br/><br/>
The print shop is open from 9 AM to 5 PM—eight hours, or 480 minutes. Once jobs stop arriving, all pending jobs still need to be done before people can leave for the day.
<br/><br/>
You have a data file showing one day’s job submissions. Your task is to write a program that will compare each of these strategies. You will find the total waiting time, and the length of the average and longest wait, for each category, under each of the queuing strategies.
<br/><br/>
Each job is on its own line, and consists of 3 entries: The arrival time (as a clock tick, an integer in the range 0-480, sorted), the category (‘A’, ‘F’, or ‘S’), and the size of the job in pages. The printer can handle 150 pages per minute but there is also a certain amount of time needed to set things up, load paper, etc. To find how long a job will take, take the number of pages, divide by 150 (keeping fractions), add 2 minutes for setup and so forth, and round to the nearest whole number.
<br/><br/>
The basic strategy for each run of the simulation is:
<br/>
•Read the data file, which is already in chronological order, with time in ticks. This data should go into a queue or list. Your program will keep 2 queues active at any one time: One of input data (all jobs, including those not yet arrived) and one of jobs that have already arrived but have not yet been handled—this will be your FIFO, SJF, or Multi-level queue.
<br/>
•Each minute:
<br/>
◦Check the front of the input data to see if any new jobs are arriving this minute. If so, add them to the ‘jobs pending’ queue and remove them from the data queue.
<br/>
◦If the printer is available:
<br/>
▪Take the next job from the jobs-pending queue. Note how long it has been waiting (current time – arrival time; yes, if the job arrived during this same tick, then the waiting time is 0), and update statistics as appropriate (you will need the number of jobs handled, the longest wait, and the total waiting time, for each category of job.)
<br/>
▪Based on the size of the job and the current time, compute the clock tick when the printer will next be available (current time + service time).
<br/>
▪Update the status of the printer as either busy or not
<br/>
◦Increment the clock.<br/>
<br/>
•Report the summary statistics.
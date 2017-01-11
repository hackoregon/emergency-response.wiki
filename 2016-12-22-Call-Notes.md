Thursday, December 22nd, 2016

**Call Summary:** Kyle Joecken had a Skype call with Oregon State University Computer Science professors Alan Fern and Prasad Tadepalli to discuss their past work, our current work, and how the two might be brought together.

Admittedly, I (Kyle) went in under the assumption I was going to pick their brains about the work they had done on a previous [paper](http://web.engr.oregonstate.edu/~afern/papers/iaai09.pdf).  Instead, they were much more curious about what we were up to and how they could work with us.  I promised to make sure they got information about the five general Hack Oregon projects, and they expressed interest in having some of their grad students replicate and improve upon their optimizations if we could provide a simulator for Portland Fire & Rescue workflow.

Of chief interest for them is the size of the Portland coverage; Corvallis only has 6 Fire Management Areas, while Portland has 30 FMAs.  As their method relied on trying various run orders, it was effectively `O(n!)` and wouldn't scale to 30 FMAs; this provides them with a data set on which they could try new ideas to streamline their work.

The simulator they used for their paper was built for them by a company called [Coelo Company of Design](http://coelo.com/).  Essentially it would need to take some parameters (to be worked out, but would likely include information on stations, engines, trucks, firefighters, and incidents) and return statistics surrounding times of arrival around Portland for some simulated incidents.

It is not absolutely necessary that we complete this simulator for them by presentation day, but if we did we might be able to parlay it into some cool map visualizations to show what we'd done.

The professors would also be willing to help with some high-level tasks around the design of the simulator to ensure that it behaves the way they would need it to.

**Additional Note:** Our contact at PF&R has said that--as they sanitize the data in a way that ensures they feel comfortable with us handling and publishing it--they consider the data publicly consumable and as such have no qualms with us sharing it with OSU or their students.  They would of course welcome any effort to help them optimize their response.
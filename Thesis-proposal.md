## Subject: Advanced Patch Tracking system

The Open Source project tend to use a lot [patches](http://en.wikipedia.org/wiki/Patch_%28computing%29) to exchange improvements and bugfixes across their geographically distributed communites. With the advent of [DVCS](http://en.wikipedia.org/wiki/Distributed_revision_control), made quite ubiquitous through software such as [git](http://git-scm.com/) and platforms such as [github](http://github.com), many different workflow appeared.

The traditional **patch&mailing list** approach is still the one mainly used by projects such as [Linux](kernel.org) while review-oriented web applications are usually shunned due their tendency of requiring specialized tools and being overall more coumbersome for casual and recurring contributors.

Right now there are [few](http://github.com/lu-zero/plaid/) [tools](http://jk.ozlabs.org/projects/patchwork/) to enhance the **patch&mailing list** experience in non-intrusive ways.

The thesis aims to 
- study the problems realated to tracking, review and integrate contributions
- improve and extend [Plaid](http://github.com/lu-zero/plaid/)
- generate metrics from the plaid database and the git tree to measure the project activity and health.

Keywords: `Flask`, `Python`, `Git`, `SOFTWARE ENGINEERING`

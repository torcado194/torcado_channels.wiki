Filtering posts is the core feature of this extension. This is a toggleable setting, changed by the 'filter posts' switch on the control panel.

This setting filters posts on the dashboard so you will only see posts from blogs sorted under currently active channels.

### What exactly does this do?
The extension immediately sorts every post sent to the dashboard. The post will be immediately hidden, then sent through a number of functions such as retrieving its blog's data, coloring the post, and adding the channel controls. 

When the 'filter posts' setting is active, the extension will check the post's blog to see if it's sorted under any of the active channels. If it isn't, the post gets completely removed. This starts when loading a new 'page', which consists of 10 posts. If it finds a post in that page of 10 posts that meets the criteria, it holds onto the post. The extension will continue to load more pages of posts until it finds 10 (or more) posts that meet the criteria, then it will send them all to the dashboard at once and stop loading more pages.

However, the amount of posts it waits for before sending to the dashboard can be changed in the extension settings (click the XKit icon on the top right, navigate to the torcado_channels extension, and change the "posts per page" setting).

If you are filtering posts to find from only a few blogs, or from blogs that post very infrequently, the extension could take VERY LONG to find enough posts. Changing the "posts per page" setting to 1 will make it show every post it finds as soon as it finds it, but the speed of new page loading is limited by tumblr.

Basically every post you'd normally see on the dashboard is always sent to the dashboard, but the extension (instantly) removes every post from blogs not in an active channel.
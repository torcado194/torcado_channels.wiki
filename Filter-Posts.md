Filtering posts is the core feature of this extension. This is a toggleable setting, changed by the 'filter posts' switch on the control panel.

This setting filters posts on the dashboard so you will only see posts from blogs sorted under currently active channels.

### What exactly does this do?
The extension immediately sorts every post sent to the dashboard. The post will be immediately hidden, then sent through a number of functions such as retrieving its blog's data, coloring the post, and adding the channel controls. 

When the 'filter posts' setting is active, the extension will check the post's blog to see if it's sorted under any of the active channels. If it isn't, the post gets completely removed. This starts when loading a new 'page', which consists of 10 posts. If it finds a post in that page of 10 posts that meets the criteria, it holds onto the post. The extension will continue to load more pages of posts until it finds 10 (or more) posts that meet the criteria, then it will send them all to the dashboard at once and stop loading more pages.

However, the amount of posts it waits for before sending to the dashboard can be changed in the extension settings (click the XKit icon on the top right, navigate to the torcado_channels extension, and change the "posts per page" setting).

If you are filtering posts to find from only a few blogs, or from blogs that post very infrequently, the extension could take VERY LONG to find enough posts. Changing the "posts per page" setting to 1 will make it show every post it finds as soon as it finds it, but the speed of new page loading is limited by tumblr.

Basically every post you'd normally see on the dashboard is always sent to the dashboard, but the extension (instantly) removes every post from blogs not in an active channel.

## Refresh warning
When changing settings while the 'filter posts' switch is on, you may see a warning appear below the extension icon informing you that a refresh is required. This is because of a few reasons. The main reason is because posts are completely removed when filtered. The only way to get them back is to refresh and filter through the pages again. Another reason is to use the refresh as a built in "apply settings" button; If a refresh (or some other command) wasn't required to remove posts and you switched off a channel by accident, the post would be removed and you'd have to turn it back on and refresh anyway. Refreshing removes these annoyances.

You can change a setting in the extension page (in the XKit popup) that will only hide posts instead of completely removing them. This will allow the extension to just show/hide posts when changing settings. THIS FUNCTION IS NOT IMPLEMENTED. WILL GREATLY HINDER PERFORMANCE AFTER FILTERING TOO MANY PAGES, AND DOESN'T ACTUALLY DO AS STATED, A REFRESH IS STILL REQUIRED TO APPLY CHANGES. I haven't decided whether I want to keep this option in or not, so for now it's just an empty option.

### TIP
You can put a "/" and a number at the end of the url to start from that "page" on the dashboard

For example, going to http://www.tumblr.com/dashboard/14 will start from "page" 14, or in other words 140 posts in. So if you've filtered through a bunch of pages and dont want to have to do that again, try this to start from an earlier time on the dash.

Or if you're trying to filter to get posts from a very small number of blogs and it's taking forever to find them, you can try skipping past some pages manually

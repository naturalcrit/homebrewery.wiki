## Force an indent ([#334](https://github.com/stolksdorf/homebrewery/issues/334))

Add this to your <style> setup:

`tab { padding-left:2em; }`

Then just put a <tab> where you want it to indent, and </tab> when you want that to end, like so:

`<tab>The adventure starts with the group walking through [Redacted] in order to reach their destination of [Redacted].</tab>`

You can alternately exchange '2em' with 'Zpx', where 'Z' equals the number of pixels you want to indent for very fine control.
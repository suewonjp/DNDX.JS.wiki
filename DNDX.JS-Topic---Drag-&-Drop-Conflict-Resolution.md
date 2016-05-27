#### What is a CONFLICT in terms of Drag & Drop interactions?
There are many technical issues to deal with when you implement some code involving Drag & Drop (D&D, hereafter) UI interactions. One issue occurs when multiple target objects are interacting with the source object (the object that is being dragged). In that case, which target should interact with the source? 

First of all, in Web graphics, when do multiple objects simultaneously come to interact with a dragging object in a D&D scenario? This won't happen most of the time, if your Web page has a simple static layout. That sort of page barely have chances of multiple UI elements overlapping with one another (except child elements touching their parent element) in the first place. 

However, this is not the case, if your page is highly dynamic, especially due to some design principles such as [SPA (Single Page Application)](http://cordova.apache.org/docs/en/latest/guide/next/index.html#link-2 ""). Dialogs or floating photo boxes or any other elements of CSS style { position : fixed } might be placed on top of other elements. Some Web applications (such as my open source Personal Knowledge Management tool, [Civilizer](http://suewonjp.github.io/civilizer/ "")) have D&D interactions with elements on dialogs or floating editors. Most of time, those floating UIs can be freely moved by the user, and cover other D&D target elements partially or entirely.

#### More detail about the issue
[[https://github.com/suewonjp/DNDX.JS/blob/gh-pages/img/cr-part-hidden.png|alt=partially-hidden-target]]

Take a look at the above figure. We have a _dialog_ and a _source_ object being dragged (with red rounding borders), and _a target object_ (with red border and black background) partially behind the dialog. The situation is, the source is touching the target behind the dialog (through the dialog!) and that target is ready to accept the source. If the user releases the mouse, the target behind the dialog will happily invoke your domain logic (such as adding/removing items or redirecting to another page and so on). This looks a  bit awkward...

Still, the situation doesn't look that serious though. Most D&D interactions implement a visual cue to tell the user that the source is enough overlapping the target so that the drop operation is available. So the user may likely realize what is going on by that visual effect and won't drop the source to the wrong target. OK, then, look at the next figure.

[[https://github.com/suewonjp/DNDX.JS/blob/gh-pages/img/cr-most-hidden.png|alt=mostly-hidden-target]]

Now the dialog is hiding most of the target (you can barely see a small bit of the borders). The user will more likely miss the object behind, and release the mouse by accident (or intentionally, to abort the drag), the drop event fires, your domain logic (for the wrong target) gets called, and then, he or she will get surprised (maybe, a lot) by that unexpected behavior of your application. An almost invisible object responds to the Drag & Drop interaction accidentally and many users can't be aware what the heck is going on.

I can tell you that there's no browser or middleware developer that cares about this trivial looking but annoying issue. However, application developers like us can't ignore this issue so easily because it's possible that your application looks less professional to whomever stumble over this kind of issue. So we are all happy to deal with this? From my experience, I can tell you that dealing with the issue on your own is not extremely difficult, but not so trivial either. I've implemented a solution for this issue into [DNDX.JS](http://suewonjp.github.io/DNDX.JS/ ""), but it wasn't that fun. I don't recommend anyone to implement his or her own. I would've used an existing solution if one was available ever. 

#### A solution from DNDX.JS
[DNDX.JS](http://suewonjp.github.io/DNDX.JS/ "") will help you if you are unfortunate enough to run into this D&D conflict issue. Before discussing the solution of DNDX.JS, we can briefly speculate about which method might do the work in perfect way. It might be **SORT**. If we can tell which object is closest to the viewer for the coordinate where the mouse cursor is located, everything will be perfect. To know which object is close to the viewer, sorting objects in the Z direction (from the monitor to the viewer) is required and sorting technique is actually used in most 3D graphics applications (e.g., 3D games). But it doesn't sound efficient at all in terms of Web application development, and at least it's not what application side should do or can do.

Rather than trying to challenge the issue in a hard way, the idea of DNDX.JS is letting the application side decide whenever conflicts occur. DNDX.JS will detect whether two targets are competing for the interaction with the source, and then it will call a user-provided callback which looks like so:

        function onConflict($srcObj, $tgtObj0, $tgtObj1) {
            // Targets corresponding to ".ui-dialog p" will have the highest priority.
            if ($tgtObj0.is(".ui-dialog p")) return $tgtObj0;
            if ($tgtObj1.is(".ui-dialog p")) return $tgtObj1;

            // ".ui-dialog" will have less but higher priority than others.
            if ($tgtObj0.is(".ui-dialog")) return $tgtObj0;
            if ($tgtObj1.is(".ui-dialog")) return $tgtObj1;

            // And you don't care about other targets. (Just first come, first served)
            return $tgtObj0;
        }

From the above callback function, $srcObj is a jQuery object for the source, $tgtObj0 and $tgtObj1 are two competing targets. What the callback is supposed to do is evaluating which target has higher priority by application-side requirements and returning such target. Then, the returned target will be chosen as the winner and only it will interact with the source while another competitors don't show up. The evaluation process is not necessarily complicated. What the above example code is trying to do is as follows:

1. If either of the targets is an element on the dialog, return that.
1. Otherwise, if either of the targets is the dialog itself, return that.
1. Otherwise, don't care. Just return the former of the two.

Here, the idea of this particular example is simple. Whenever a dialog joins the interaction, you just give higher priority to targets on the dialog or dialog itself. 

The evaluation process totally depends on your application. If your app has a dialog as an only floating UI element, this sort of simple logic will be sufficient. But the callback might be more complex depending on your application requirements. So strictly speaking, DNDX.JS doesn't provide a general out of box solution. I admit it delegates some work on application side, but it's more flexible in my humble opinion. (And I doubt general solutions exist for this issue)

My open source application, [Civilizer](http://suewonjp.github.io/civilizer/ "") has a highly dynamic page and it has many floating UIs like dialogs, overlay boxes, an editor, tool bars and so on. Of course, I needed to write a lot more complicated evaluation logic. But the good thing is, I can control the situation and my app will less likely make unhappy users when it comes to D&D interactions. 

#### Two details regarding the DNDX.JS solution.
One detail notice is that the callback may be called more than once because the number of simultaneously competing targets might be more than 2. DNDX.JS will pick the two targets every time a conflict occurs, one is the current winner and the other is a new challenger. What you need to do remains the same. After comparing the two, just return whichever fits your requirements.

One more detail is [.nullify()](https://github.com/suewonjp/DNDX.JS/blob/master/api-docs.md/#nullify "") method DNDX.JS offers. Let's assume you have a dialog that has nothing to do with any of D&D operations. But as illustrated in the 2nd figure above, it's still problematic if you don't take care. Users would release their mouse button to abort the drag operation on UI elements which they assume are no targets. But when real targets are hidden behind the dialog, an unexpected interaction will be triggered surprisingly. .nullify() is handy for this situation. See the following code.

        dndx(".draggable", ".ui-dialog")
            .onconflict(onConflict)
            .nullify();

Assume that source objects are represented by ".draggable" class and dialog objects are represented by ".ui-dialog" class. The dialogs will respond and accept the source, but won't trigger anything due to configurations by .nullify(). There will be no visual effect or no callback invocation. This will be useful because it will prevent any of unwanted D&D interactions accidentally triggered by some hidden targets behind the dialogs. Notice that **just calling .nullify() is not enough. You still need to implement your conflict resolution callback** so that the dialogs have higher priority.

Please, check out the [demo](http://suewonjp.github.io/DNDX.JS/ "") and [API documentation](https://github.com/suewonjp/DNDX.JS/blob/master/api-docs.md "") for more detail.
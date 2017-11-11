> This is incomplete because I still try to figure out the correct two bible long commandline to invoke puppet successfully in a standalone context (without fiddling with the standard system settings).

# Running puppet

> Remember:  This here is all about running puppet standalone.  No server here.  No server wanted!

- Well, this should be easy, right?  Running something like `puppet`, right?
- We are familiar with things like this, like `bash script` or `tcl script` or ..

Nope! Wait! Puppet's different! Of course!  Here is how to run it directly from commandline and scripts.

## Run from terminal

    puppet apply --verbose --debug site.pp

- `apply` means, do what `site.pp` says.
- `--verbose` is needed, because Puppet is designed to run by a service.  However if you invoke it via commandline you want to know what puppet does.
- `--debug` is needed to really understand, what's going on.  Trust me.  You need it.  Always.  Never leave it away.  Period.

## Get help

    puppet help apply | less

Yes, documentation of puppet is very thorough.  But it does not help much, until you understand, how Puppet works.  Then it is handy.

> Q: Is there a way to reduce the output, such that unnecessary bloat vanishes?  Things like `AUTHOR` and `COPYRIGHT`?  I really do not need that.  It distracts me from my work as it takes up too much screen space.
>
> Looks like this needs a shell command to be wrapped properly.
>
> Also `puppet help` often takes ages.  This is because Puppet need to assemble all the bits and extensions available, which takes it's time on a busy machine.  Looks like this information also needs to be cached to speedup the process if you really want to work with puppet.

But wait, that's only a fraction of the whole story.  If you really want to know what the command can do and which options exist, do:

    puppet apply --genconfig | less

Yeah.  Run it.  And have a happy new heart attack.  You have been warned!


## Test a script

    puppet apply --noop --test --debug site.pp

- `--noop` is not part of `--test`.  WTF?!?
- `--test` includes `--verbose`
- `--test` does not include `--debug`.  But you want it.  For sure.


## Run from script

    puppet --verbose --debug --detailed-exitcodes site.pp


# Unsolved bits

- What is `puppet apply --write-catalog-summary <<< ''` supposed to do?  Is it a time stealer or does it have a good purpose?

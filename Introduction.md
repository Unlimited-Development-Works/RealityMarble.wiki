# Reality Marble

Reality marble is a totally functional computing system.

### Related Projects

 - [Urbit: An Operating Function](http://urbit.org/preview/~2015.9.25)
 - [Unison: A Next-Generation Programming Platform](http://unisonweb.org/)
 - [NixOS: The Purely Functional Linux Distribution](https://nixos.org)
 - [IPFS: InterPlanetary File System](https://ipfs.io/)
 - [Houyhnhnm Computing](https://ngnghm.github.io/)

### Operating Function

```
operatingFunction :: (State -> Event -> State) -> (Seq Event) -> (Seq State)
operatingFunction o e = foldl o (BootstrapState) e
```

Fundamentally the entire machine is a single function (the operating function) which processes events (user input, or network packets) into states. Any state of the machine is simply a function of the historical event log.

##### (State -> Event -> State)

This is the guts of the machine, a function which takes the current state of the machine and an event, and produces a new state.

##### (Seq Event)

This is the infinite sequence of all events the machine machine ever receives - user inputs and communication from other machines.

##### (Seq State)

This is the result of the operating function - a sequence of machine states.

##### foldl o (BootstrapState) e

Finally this is the entire implementation of the operating function - simply folding over the sequence of events (with an initial BootstrapState as the starting state)

##### BootstrapState

The Bootstrap is a minimal machine state which acts akin to a bootloader for a classical Operating System. All machines start with a minimal bootstrap.

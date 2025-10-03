# Housing Studio

*A Hypixel Housing editor with superpowers.*


HSL is a powerful scripting language frontend for [Hypixel Housing](https://hypixel.fandom.com/wiki/Housing), allowing you to write clean, structured code that compiles into native Hypixel in-game actions.

Instead of fighting with the in-game UI, write expressive scripts that generate housing actions and logic — all with syntax inspired by modern programming languages.

## Get started in 5 minutes

Setting up your first game should be the easiest part of getting started. With clear functionalities, bunch of examples, quick guides, you'll be up and running within minutes—not hours.

Explore the capabilities of Hypixel housing to the maximum.

No guesswork, no complexity—just your first successful game, fast.

```rust
@loop(1m30s)
fn myTimerTask() {
    giveItem(Material::Stone, slot=Slot::Hand)

    stat player stones: int
    stones++

    chat($"You have total {stones} stone blocks")
}
```

## Join a community of minigame developers

Join our [Discord community](https://discord.com/invite/mr2aDBn8jx) to post questions, get help, and share resources with many like-minded developers.

## Read the documentation

Check out the detailed [documentation](https://docs.housing-studio.org/) to read about installation, creating your first game and advanced usage.

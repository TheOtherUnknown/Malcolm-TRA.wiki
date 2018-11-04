## Adding commands and events

Following `discordrb`'s [documentation](http://www.rubydoc.info/gems/discordrb), adding new commands and events is "easy"

### Adding a command

Create a new `*.rb` file here for your command: `/src/modules/commands/my_command.rb`

Start with the following structure, and fill in whatever you would like that command to do, following `discordrb`'s documenation:

```ruby
module Bot::DiscordCommands
  # Document your command
  module MyCommand
    extend Discordrb::Commands::CommandContainer
    command :my_command do |event|
      # do discord things!
    end
  end
end
```

Save the file, and start the bot. The new command file will be detected and added into the bot automatically.

### Adding an event

Create a new `*.rb` file here for your command: `/src/modules/events/my_event.rb`

Start with the following structure, and fill in whatever you would like that command to do, following `discordrb`'s documenation:

```ruby
module Bot::DiscordEvents
  # Document your event 
  module MyEvent
    extend Discordrb::EventContainer
    member_join do |event|
      # do discord things!
    end
  end
end
```

Save the file, and start the bot. The new event file will be detected and added into the bot automatically.

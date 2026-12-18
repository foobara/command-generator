# Foobara::CommandGenerator

`foobara-command-generator` quickly generates a Foobara command and spec.

## Installation

Add `foobara-command-generator` to your Gemfile or .gemspec file and `bundle install`.

Or even just `gem install foobara-command-generator` if playing with it directly.

## Usage

Inside your project's root directory, run the command generator like so:

```bash
foob g command -n SomeOrg::SomeDomain::SomeCommand
```

This will write the command and the spec files into the current directory and then run RuboCop on the result:

```ruby
src/some_org/some_domain/some_command.rb
spec/some_org/some_domain/some_command_spec.rb
```

## Contributing

Contributions are welcome on Github at [foobara/command-generator](https://github.com/foobara/command-generator)

To work on an existing issue or submit a Pull Request:

1. Fork the repository and clone it onto your local machine
2. Run `bundle install` to install dependencies
3. Run `rake` to ensure that everything works as expected before making any changes.
4. Implement your changes
5. Re-run `rake` to make sure that all tests and Rubocop pass
6. Commit your changes, push to Github and open a pull request for review

## License

This project is licensed under the MPL-2.0 license. Please see[LICENSE.txt](LICENSE.txt) for more information.

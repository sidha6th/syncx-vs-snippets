# Flutter SyncX Snippets

A VS Code extension that provides code snippets for [***SyncX***](https://pub.dev/packages/syncx), a lightweight, flexible Flutter state management library with notifiers and reactive UI updates, inspired by provider, bloc, and riverpod.

## About SyncX

SyncX is a lightweight, flexible state management solution for Flutter that provides notifiers, builders, and consumers for reactive UI updates with minimal boilerplate. It's designed for developers who want a simple, composable, and powerful way to manage state in their Flutter apps.

### Key Features of SyncX

- 🔄 **Notifier-based state management**: Simple, extendable notifiers for your app's state
- 🏗️ **Builder widgets**: Easily rebuild UI in response to state changes
- 👂 **Listener widgets**: React to state changes with side effects
- 🪶 **Minimal boilerplate**: Focus on your app logic, not on wiring up state
- ⚡ **Async state support**: Built-in support for loading, data, and error states in async flows

## Features

This extension provides 7 useful code snippets to speed up your SyncX development:

### Available Snippets

| Prefix | Description | Snippet Type |
|--------|-------------|--------------|
| `snt` | Syncx Notifier Class | Creates a basic Notifier class with onInit method |
| `sant` | Syncx Async Notifier Class | Creates an AsyncNotifier class with async onInit |
| `sre` | Syncx context.read | Quick snippet for reading notifier from context |
| `sanl` | Syncx Async Listener Widget | AsyncNotifierListener widget for listening to state changes |
| `sanb` | Syncx Async Notifier Builder | AsyncNotifierBuilder widget for building UI based on async state |
| `stmplt` | Syncx Complete Page Template | Full page template with NotifierRegister and NotifierBuilder |

## Installation

1. Install the extension from the VS Code marketplace
2. Open any `.dart` file in your Flutter project
3. Start typing the snippet prefix (e.g., `snt`) and press Tab to insert the snippet

## Usage Examples

### Basic Notifier (`snt`)
```dart
class CounterNotifier extends Notifier<int> {
  CounterNotifier() : super(0);

  @override
  void onInit() {
    // Initialize if needed
    super.onInit();
  }

  void increment() => setState(state + 1);
}
```

### Async Notifier (`sant`)
```dart
class GreetingAsyncNotifier extends AsyncNotifier<String> {
  GreetingAsyncNotifier() : super();

  @override
  Future<AsyncState<String>> onInit() async {
    await Future.delayed(const Duration(seconds: 2));
    return const AsyncState.data('Hello from AsyncNotifier!');
  }
}
```

### Complete Page Template (`stmplt`)
```dart
class MyPage extends StatelessWidget {
  const MyPage({super.key});

  @override
  Widget build(BuildContext context) {
    return NotifierRegister(
      create: (_) => CounterNotifier(0),
      builder: (context, child) {
        return Scaffold(
          appBar: AppBar(title: const Text('My Page')),
          body: Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              children: [
                NotifierBuilder<CounterNotifier, int>(
                  builder: (context, state) {
                    return Text('Count: $state');
                  },
                ),
                ElevatedButton(
                  onPressed: () => context.read<CounterNotifier>().increment(),
                  child: const Text('Increment'),
                ),
              ],
            ),
          ),
        );
      },
    );
  }
}
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This extension is licensed under the MIT License.

## Links

- [SyncX Package on pub.dev](https://pub.dev/packages/syncx)
- [SyncX GitHub Repository](https://github.com/sidha6th/syncx)

---

**Enjoy building Flutter apps with SyncX! 🚀**
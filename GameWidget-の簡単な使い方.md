## ボタンを画面に配置してタップを受け取るまで

### 1. Scene を用意する

```swift
import SpriteKit

class Scene: SKScene {
    override func didMove(to view: SKView) {
        // your implementation
    }
}
```

### 2. ボタンのタップを受け取れるようにする

```swift
import GameWidget

class Scene: SKScene, ButtonResponder {
    override func didMove(to view: SKView) {
        // your implementation
    }

    func touchDownButton(notification: Notification) {
        // your implementation
        print(self.getButtonEvent(notification)) // get button event
    }

    func touchUpButton(notification: Notification) {
        // your implementation
    }
}
```
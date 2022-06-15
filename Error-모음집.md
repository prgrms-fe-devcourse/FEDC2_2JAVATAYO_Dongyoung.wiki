# storyBook router오류
## 🚨 오류

![image](https://user-images.githubusercontent.com/87519250/173713570-77a6b14e-802a-4709-ba25-0325780e215c.png)

## ✨ 해결
`<BrowserRouter>`로 한번 감싸니 storyBook에 보인다.

```
import { BrowserRouter } from "react-router-dom";
export const Default: ComponentStory<typeof Header> = (args) => {
  return (
    <BrowserRouter>
      <Header {...args}></Header>;
    </BrowserRouter>
  );
};
```
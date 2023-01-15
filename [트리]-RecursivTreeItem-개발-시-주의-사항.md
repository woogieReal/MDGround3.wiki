# RecursivTreeItem
## 기본 설명
* **DrawerSection**에서 각각의 트리(폴더, 파일)를 구성하는 재귀함수 컴포넌트
* 트리의 타입이 **폴더**일 경우 하위 트리(treeChildren)가 있을 수 있으며 이는 **재귀함수**로 렌더링 된다.

<br>

## 주의해야 하는 이유
* **RecursivTreeItem**은 아래와 같은 계층구조를 가진다.
```
pages/tree/index.tsx
  > components/tree/sections/drawerSection.tsx
     > components/tree/modules/recursivTreeItem.tsx
```
* 그렇기 때문에 상위컴포넌트의 state가 변해 리렌더링 될 경우, 하위 모든 RecursivTreeItem이 **리렌더링**된다.
* 사용자가 많은 트리를 화면에 노출하고 있을 때(대략 300개 이상) 상위 컴포넌트의 state 변경은 모든 RecursivTreeItem의 리렌더링을 불러온다.
* 이는 심각한 성능상 문제를 일으킴으로 개발 시에 주의를 요한다.

<br>

## 개발 규칙
### RecursivTreeItem의 props제한
* RecursivTreeItem은 최대한 리렌더링을 피하는 것을 개발 시 우선사항으로 둔다.
* 상위 컴포넌트의 state 변화에 의한 리렌더링은 피해야 함으로 필수적인 경우가 아니라면 props로 내리는 것을 삼가한다.
* 이는 DrawerSection에서 RecursivTreeItem 뿐만 아니라, 상위 RecursivTreeItem에서 하위 RecursivTreeItem으로의 경우에도 유효하다.
* 트리를 우클릭하여 실행하는 이벤트의 경우 RecursivTreeItem에서 정의하는 것이 자연스러우나, 하위 컴포넌트로의 props를 줄이기 위해, 
DrawerSection의 **methodType**과 **methodTargetTree**의 **setter**를 props로 넘겨 컨텍스트에서 실행될 이벤트와 타겟트리를 지정하고 있다.

<br>

### RecursivTreeItem의 memoization
* RecursivTreeItem은 최대한 리렌더링을 피하기 위해 아래 처럼 memoization을 사용하고 있다.
* 불가피하게 props를 내려야 하는 경우 **checkEqual** 메소드에 항목을 추가하여 **반드시** 변화여부를 체크하여 렌더링 되도록 한다.
* 그리고 props의 변화여부와 관게없이 리렌더링 되어야 하는겨우 해당 tree의 treeStatus를 **TreeStatusInfo.RE_RENDER**('reRender')으로 바꾼다.

``` javascript
const RecursivTreeItem = ({ 
  treeItem
, sameDepthTreeNames
, setTrees
, setMethodType
, setMethodTargetTree
, setContextEvent 
}: Props) => {

...

  return (
    ...
  )
}

const checkEqual = (prev: Readonly<Props>, next: Readonly<Props>): boolean => {
  const isEqual = (
    next.treeItem.treeStatus !== TreeStatusInfo.RE_RENDER
    && prev.treeItem === next.treeItem
    && prev.sameDepthTreeNames === next.sameDepthTreeNames
    && prev.setTrees === next.setTrees
    && prev.setMethodType === next.setMethodType
    && prev.setMethodTargetTree === next.setMethodTargetTree
    && prev.setContextEvent === next.setContextEvent
  );
  if (next.treeItem.treeStatus === TreeStatusInfo.RE_RENDER) {
    // console.log(next.treeItem);
    next.treeItem.treeStatus = TreeStatusInfo.DEFAULT;
  }
  return isEqual;
}

export default React.memo(RecursivTreeItem, checkEqual)
```



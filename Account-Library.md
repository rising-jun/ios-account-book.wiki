# 가계부앱 사용 기술 정리.
----

## 1. 아키텍쳐 선택. MVC vs MVVM
  - (여러 블로그에서 말하는) MVC의 장점 : 설계가 MVVM보다 편하여 비용이 적고 모델테스트에 집중할 수 있다.
  - (여러 블로그에서 말하는) MVVM의 장점 : View와 ViewModel의 분리가 되어 View테스트가 좋다.
> MVVM을 선택 : View에 대한 테스트도 공부해보고 싶고, 
>
> RxSwift와 잘 어울린다 하는데 이를 사용해보며 직접 체감해보고 싶었기에 MVVM을 채택하였습니다.
>
> 학습목적이 아닌 서비스 구현으로 개발한다면 MVC로도 잘 어울리는 앱인것 같습니다. (설계비용이 적고 모델테스트에 집중하기 좋고 View가 단순하기 때문)
## 2. RxSwift 사용 이유.
> 비동기 코드를 swift방식으로 가독성좋게 작성 가능합니다. ( KVO, DispatchQueue )
>
> MVVM을 채택했기에 UI와 ViewModelState의 Binding의 장점을 직접 체감해 볼 수 있기에, ( RxCocoa, Driver )
>
> ViewModel 테스트도 공부해보기 위해. ( 참고 : https://blog.gangnamunni.com/post/HealingPaperTV-ViewModel-Test/ )
>
> 유사 라이브러리 : combine
>
> combine은 RxCocoa와 같은 기능이 없기에 MVVM에서 ViewState와 View의 binding시 KVO를 구현해줘야 하는 비용이 발생합니다.
>
## 3. RxDataSource 사용 이유.
> Repository에서 받은 데이터를 바로 TableView에 binding하기 위해. -> View에 작성해야할 코드 줄일 수 있습니다. -> RxDataSource에서 생성과 동시에 데이터를 설정할 수 있습니다.
> 
## 4. SnapKit 사용 이유.
> SnapKit을 사용하지 않고 AutoLayout을 설정한다면 코드량이 엄청 많아지고, 가독성이 떨어지기에 SnapKit을 사용하였습니다.
>
## 5. Firebase 사용 이유.
> 가계부 정보를 저장하기 위해 Firebase를 사용하였습니다. 내부 데이터(Realm, CoreData)에 저장할 수 있지만, 로그인 기능을 사용하고, 
> 다른 기기에서도 가게부정보를 확인할 수 있기에 서버와 같은 Firebase를 사용하였습니다.
> 
## 6. GoogleSignIn 사용 이유.
> 여러가지 SNS 로그인 중 GoogleSignIn을 선택한 이유는 Firebase에서 관리하기 편하고 구현하기도 간단하여 이를 선택하였습니다.
> 
## 7. Lottie 사용 이유.
> 로딩화면에서 보여지는 애니메이션을 사용하기 위해 Lottie를 사용하였습니다.
>
## 8. charts 사용 이유.
> 사용자의 소비패턴을 시각적(차트)으로 보여지기 위해 사용하였습니다.
> 

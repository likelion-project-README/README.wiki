### 탭 메뉴 프로필 버튼 이슈
    
- **문제 상황** : 타 유저의 프로필 페이지에서 탭 메뉴의 프로필 버튼(내 프로필)을 클릭 시 정상적인 페이지 렌더링이 이루어지지 않음
    
    - **의도했던 기능** : 탭 메뉴의 프로필 버튼 클릭 시 useNaviate를 통해 URL을 변경시켜주고, 그에 맞는 페이지를 렌더링하는 기능

    <br>
    
    - **발생한 현상(트러블) :** 탭 메뉴의 프로필 버튼 클릭시, 브라우저상의 URL은 변하지만 페이지가 렌더링되지 않는 현상 발생
    
 
      ![발생한현상 PNG](https://user-images.githubusercontent.com/112460506/210622371-c282c381-400f-4507-a127-a2bec0197b5d.png)


    <br>

- **트러블 원인 추론** 
    
    useNavigate를 통해 URL 변경 시, 이전 페이지와 이후 페이지가 params 값만 다르고 그 외의 경로는 같다면, Route가 element 요소 전체를 새로 렌더링하지는 않아서 생기는 것 같다.
    
   ![트러블원인 PNG](https://user-images.githubusercontent.com/112460506/210622874-f91acd51-ef0a-4162-b1b3-d49c1c5638b5.png)

    <br>



- **해결 방법**

    - **트러블 해소과정 1** : console.log를 통한 디버깅으로 URL이 변하는 것은 useParams를 통해 실시간으로 받아올 수 있는 것이 확인되었다. (URL의 다른부분은 동일했고, id params만 변경되는 구조이기에 useParams 사용)

       
      ![트러블해소과정 PNG](https://user-images.githubusercontent.com/112460506/210622511-63a9831a-329b-4fbd-af5e-1ef7c1c7ca89.png)

    <br>

    - **트러블 해소과정 2 :** 현재페이지의 id Params를 저장하는 const 변수값 하나와, 다른 프로필 페이지로 이동 시에 이를 확인할 수 있도록 하기 위해 useState로 상태 값을 따로 관리해주었다.
        
        상태 값의 경우, 이전 페이지와 현재 페이지의 id 값이 다르다면 현재 페이지의 id 값을 저장하도록 하였다.
        
    <br>

    - **트러블 해소과정 3 :** 기존의 const 변수에 저장되어 각각의 컴포넌트로 내려준 id params를 state 값으로 변경하여 내려주었다. 따라서 state 값이 변경되면 하위 컴포넌트들이 리렌더링되어 트러블을 해결할 수 있었다.
    
    <br>

    ```jsx
    const Profile = () => {
    
    	{/*---------------- 중략 ---------------*/}
      const [modalData, setModalData] = useState(null);
      const loginedAccountName = useRecoilValue(accountnameData);
      **const accountName = useParams().id;
      const [test, setTest] = useState(useParams().id);**
      const [isAlertOpen, setIsAlertOpen] = useState(false);
      const [alertType, setAlertType] = useState('');
    
    	{/*---------------- 중략 ---------------*/}
    
      useEffect(() => {
        chkIsMine();
      }, [test]);
    
      **useEffect(() => {
        if (test !== accountName) {
          setTest(accountName);
        }
      });**
    
      return (
        <>
          <S.ProfileWrap
            onClick={handleModalClose}
            className='max-width min-width wrapper-contents'
          >
            <ProfileDiv isMine={isMine} accountName={**test**} />
            <ProductDiv
              accountName={**test**}
              isModalOpen={isModalOpen}
              isMine={isMine}
              setIsModalOpen={setIsModalOpen}
              setModalType={setModalType}
              setModalData={setModalData}
            />
    			{/*---------------- 중략 ---------------*/}
    			</S.ProfileWrap>
        </>
      );
    };
    ```

    <br>

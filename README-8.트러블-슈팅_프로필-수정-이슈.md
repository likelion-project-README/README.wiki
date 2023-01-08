### 프로필 수정 이슈
    
- **문제상황**
    - 프로필 수정 페이지에서 계정 ID 수정 후 내 프로필 화면으로 진입하면 url의 파라미터도 제대로 수정되고 수정된 유저정보도 제대로 뜨지만 해당 계정이 내 계정임을 인식하지 못하고 삭제, 수정버튼이 아니라 팔로우 버튼이 뜨는 문제가 발생했다.

<br>
    
![editProfile](https://user-images.githubusercontent.com/112460506/210629262-8a8bc30c-aeac-4fe2-a3cd-ca52d4791b62.gif)

<br>

- **트러블 원인 추론**
    - 프로필 페이지에서 내 프로필과 타 유저 프로필을 구분하는 과정
        
        ```jsx
        const [isMine, setIsMine] = useState(null);
        const loginedAccountName = useRecoilValue(accountnameData);
        const accountName = useParams().id; 
        
        const chkIsMine = () => {
            if (loginedAccountName === accountName) {
              setIsMine(true);
            } else {
              setIsMine(false);
            }
          };
        
        useEffect(() => {
            chkIsMine();
        }, []);
        
        ```
        
    1. 프로필 페이지의 url에 파라미터로 들어가 있는 계정 ID를 useParams로 받아와 accountName 변수에 저장한다.
    2. 로그인 시 해당 유저의 계정 ID를 저장한 atom(accountnameData)의 값을 읽어와 loginedAccountName 변수에 저장한다.
    3. 로그인한 유저의 계정 ID(loginedAccountName)와 해당 프로필 페이지 주소의 계정 ID(accountName)가 일치할 경우 isMine 값을 true로 설정해 내 프로필에 맞는 컴포넌트를 보여준다. (프로필 수정, 상품등록 버튼)
    4. 일치하지 않을 경우엔 inMine이 false가 되어 타 유저의 프로필 컴포넌트를 보여준다. (팔로우 버튼)
    
    - 문제코드
        
        ```jsx
        const [userName, setUserName] = useState('');
        const [userId, setUserId] = useState('');
        const [userIntro, setUserIntro] = useState('');
        const [userImg, setUserImg] = useState('');
        
        // onChange : 계정ID 중복 검사
        const handleUserIdDuplicate = async (e) => {
          const testUserId = e.target.value;
          setUserId(testUserId);
          const validMsg = await accountnameValidAPI(testUserId);
          if (validMsg.message === '이미 가입된 계정ID 입니다.') {
            setValidId(false);
            setUserIdMsg('*이미 사용 중인 ID입니다.');
          }
          // 유저 자신의 아이디는 중복 검사 제외
          if (testUserId === accountName) {
            setValidId(true);
            setBtnActive(true);
          }
        };
        
        // 프로필 수정
        const editProfile = async (e) => {
            e.preventDefault();
            if (btnActive) {
              await editProfileAPI(userName, userId, userIntro, userImg);
              navigate(`/profile/${userId}`);
            }
          };
        ```
        
        프로필 수정 페이지에서 유저가 input창에 입력한 아이디 값이 유효성 검사 및 중복검사를 통과하면 setUserId 함수를 통해 곧바로 userId 값이 변경된다. 프로필 수정 API를 사용해 프로필이 수정된 후 navigate 함수로 변경된 userId에 따른 새로운 프로필 페이지로 이동되게 했다.  
        하지만 변경된 계정 계정 ID를 기존 atom에 다시 설정해주지 않아 프로필 페이지에서 loginedAccountName(로그인 시 저장한 계정 ID atom value)과 accountName(현재 프로필 페이지의 파라미터)가 일치하지 않았기 때문에 내 계정으로 인식하지 못하는 문제가 발생한 것이었다.

<br>

- **해결 방법**
    - 수정된 계정 ID를 다시 atom에 저장해 다른 컴포넌트에서도 해당 계정 ID를 공유할 수 있도록 변경하여 해결했다.
        
        ```jsx
        import { accountnameData, profileImageData } from '../../atoms/LoginData';
        
        const setEditedProfileImg = useSetRecoilState(profileImageData);
        const setEditedAccoutName = useSetRecoilState(accountnameData);
        
        //프로필 수정
        const editProfile = async (e) => {
            e.preventDefault();
            if (btnActive) {
              const convertedUserImg = await urlToFileObject(userImg);
              const uerImg = await uploadImgAPI(convertedUserImg);
              const updatedUserData = await editProfileAPI(
                userName,
                userId,
                userIntro,
                uerImg,
              );
              **setEditedProfileImg(updatedUserData.image);
              setEditedAccoutName(updatedUserData.accountname);**
              if (validId) {
                navigate(`/profile/${userId}`);
              }
            }
          };
        ```
        
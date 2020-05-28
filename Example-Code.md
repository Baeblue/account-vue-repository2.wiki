# Methods involved in Account  

1. The method used to get the household list - Server  

        @GetMapping("/list")
        public List<Account> getList() {
        System.out.println("Get a List...");

        List<Account> list = repository.findAll();

        // 현재 년/월에 충족되는 account 만 filter 해서 Front 에 전달
        TimeZone tz = TimeZone.getTimeZone("Asia/Seoul");
        Calendar cal = Calendar.getInstance(tz);
        System.out.println(cal.get(Calendar.YEAR) + "-" + (cal.get(Calendar.MONTH)+1) + "-" + cal.get(Calendar.DATE));

        List<Account> filteredList = list.stream()  
                // 현재 년/월에 해당하는 데이터만 추출하기 위해 filter 함수를 사용
                .filter(a -> a.getYearMonth().equals(cal.get(Calendar.YEAR) + "-" + (cal.get(Calendar.MONTH) + 1)))
                .collect(Collectors.toList());

        filteredList.sort((a1, a2) -> a2.getId().compareTo(a1.getId()));

        return filteredList;
        }  
    List<Account>에서 현재 년/월에 해당하는 데이터만 추출하기 위해 filter 함수를 사용하였습니다.
    나중에 입력한 값이 맨 위에 오도록 sort를 이용해 재정렬해주었습니다.

2. Using Ajax - Client  
  
        mounted() {
          this.getAccounts();
        },
        methods: {
          getAccounts() {
            ApiSvc.get("/list")
              .then(res => {
                this.accounts = res.data;
                // initialize total value.
                this.total = res.data
                  .map(obj => obj.price)
                  .reduce((price1, price2) => price1 + price2, 0)
                  .toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
              })
              .catch(e => console.log(e));
          },  
    Ajax를 이용해 필요한 데이터만을 가져왔습니다.
    Client 단에서 total을 가공하였습니다.

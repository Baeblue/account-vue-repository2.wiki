# Methods involved in Account  

1. The method used to get the household list - Server  
  
        @PostMapping("/monthly")
        public List<Account> findByDate(@RequestBody SelectedDate selectedDate) {
            System.out.println("Get a List...");
    
            List<Account> list = repository.findAll();
    
            String selectedYear = selectedDate.getYear();
            String selectedMonth = selectedDate.getMonth();
            System.out.println(selectedYear + "-" + selectedMonth);
    
            // 원하는 달의 리스트만 filter해서 Front에 전달
            List<Account> selectedList = list.stream()
            .filter(a -> a.searchedYearMonth().equals(selectedYear + "-" + selectedMonth))
            .collect(Collectors.toList());
    
            // 나중에 입력한 값이 맨 위에 오도록 sort를 이용해 재정렬
            selectedList.sort((a1, a2) -> a2.getId().compareTo(a1.getId()));
    
            return selectedList;
        }


2. Using Ajax - Client  
  
        mounted() {
          this.getAccounts();
        },
        methods: {
          getAccounts() {
            // Ajax를 이용해 필요한 데이터만을 요청
            ApiSvc.get("/list")
              .then(res => {
                this.accounts = res.data;
                // initialize total value. 누적 지출액 계산
                this.total = res.data
                  .map(obj => obj.price)
                  .reduce((price1, price2) => price1 + price2, 0)
                  .toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
              })
              .catch(e => console.log(e));
          },  

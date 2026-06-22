BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)
1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
1.1. Không kiểm tra dữ liệu đầu vào (Validation)

Đoạn code không kiểm tra:

fromAccountId hoặc toAccountId có tồn tại hay không.
amount <= 0.
Chuyển tiền cho chính tài khoản.
Tài khoản nguồn có đủ số dư hay không.

Ví dụ:

transfer(1L, 2L, -1000);

Kết quả:

from.setBalance(from.getBalance() + 1000);
to.setBalance(to.getBalance() - 1000);

Dẫn tới sai lệch dữ liệu nghiêm trọng.

1.2. Nguy cơ NullPointerException
Account from = accountRepository.findById(fromAccountId).orElse(null);

Nếu tài khoản không tồn tại:

from.setBalance(...)

sẽ gây:

NullPointerException

làm ứng dụng lỗi runtime.

1.3. Không kiểm tra số dư

Hiện tại:

from.setBalance(from.getBalance() - amount);

Nếu tài khoản có:

100.000đ

nhưng chuyển:

500.000đ

thì số dư sẽ thành:

-400.000đ

Vi phạm nghiệp vụ ngân hàng.

1.4. Không quản lý Transaction

Giả sử:

accountRepository.save(from);

thành công.

Nhưng:

accountRepository.save(to);

bị lỗi Database.

Kết quả:

Tài khoản A đã bị trừ tiền
Tài khoản B chưa nhận tiền

=> Mất tiền.

Đây là lỗi cực kỳ nghiêm trọng trong hệ thống tài chính.

1.5. Không bắt Exception

Hiện tại mọi lỗi đều đẩy thẳng lên trên:

DatabaseException
NullPointerException
DataIntegrityViolationException
...

Không có xử lý nghiệp vụ rõ ràng.

1.6. Không có Logging

Không biết:

Ai chuyển tiền
Chuyển bao nhiêu
Chuyển lúc nào
Thành công hay thất bại

Điều này gây khó khăn khi:

Audit
Điều tra sự cố
Truy vết giao dịch
1.7. Không trả về kết quả chuẩn

Hiện tại:

public void transfer(...)

Không biết:

Thành công hay thất bại
Mã lỗi là gì
Thông tin giao dịch

Khó tích hợp với API hoặc Frontend.

2. Chuỗi Prompt cải tiến đầu ra
Vòng 1 - Robustness
Bạn là Senior Java Backend Developer.

Hãy refactor đoạn code chuyển tiền giữa hai tài khoản sau:

Yêu cầu:

1. Kiểm tra tài khoản nguồn tồn tại.
2. Kiểm tra tài khoản đích tồn tại.
3. Kiểm tra số tiền chuyển > 0.
4. Kiểm tra tài khoản nguồn đủ số dư.
5. Không cho phép chuyển tiền cho chính mình.
6. Tạo và sử dụng các Custom Exception:
   - AccountNotFoundException
   - InvalidAmountException
   - InsufficientBalanceException
   - SameAccountTransferException
7. Code phải dễ đọc và tuân thủ Clean Code.
8. Trả về mã nguồn Java hoàn chỉnh.
Vòng 2 - Maintainability / Clean Code
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Sử dụng Spring Boot.
2. Thêm @Transactional để đảm bảo tính ACID.
3. Nếu bất kỳ lỗi nào xảy ra thì rollback toàn bộ giao dịch.
4. Tích hợp Lombok.
5. Sử dụng @Slf4j để log:
   - Bắt đầu giao dịch
   - Thành công
   - Thất bại
6. Log phải chứa:
   - fromAccountId
   - toAccountId
   - amount
7. Tuân thủ nguyên tắc Clean Code và SOLID.
8. Trả về mã nguồn hoàn chỉnh.
Vòng 3 - Context-Specific Tuning
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Không trả về void.
2. Thiết kế TransactionResult gồm:
   - transactionId
   - status
   - message
   - timestamp
3. Trả về TransactionResult khi giao dịch thành công.
4. Viết JUnit 5 + Mockito Test.
5. Kiểm thử trường hợp:
   - Tài khoản nguồn không đủ số dư.
6. Đảm bảo test kiểm tra đúng Exception được ném ra.
7. Trả về đầy đủ source code production và test code.
3. Mã nguồn Java đã tối ưu
Custom Exceptions
public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) {
        super(message);
    }
}
public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(String message) {
        super(message);
    }
}
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}
public class SameAccountTransferException extends RuntimeException {
    public SameAccountTransferException(String message) {
        super(message);
    }
}
TransactionResult
import lombok.Builder;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@Builder
public class TransactionResult {

    private String transactionId;
    private String status;
    private String message;
    private LocalDateTime timestamp;
}
AccountService
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            double amount) {

        log.info(
                "Transfer started: from={}, to={}, amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        if (fromAccountId.equals(toAccountId)) {
            throw new SameAccountTransferException(
                    "Cannot transfer to same account");
        }

        if (amount <= 0) {
            throw new InvalidAmountException(
                    "Amount must be greater than zero");
        }

        Account from = accountRepository
                .findById(fromAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Source account not found"));

        Account to = accountRepository
                .findById(toAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Destination account not found"));

        if (from.getBalance() < amount) {
            throw new InsufficientBalanceException(
                    "Insufficient balance");
        }

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        String transactionId = UUID.randomUUID().toString();

        log.info(
                "Transfer successful: transactionId={}",
                transactionId
        );

        return TransactionResult.builder()
                .transactionId(transactionId)
                .status("SUCCESS")
                .message("Transfer completed successfully")
                .timestamp(LocalDateTime.now())
                .build();
    }
}
JUnit 5 + Mockito Test
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account source;
    private Account destination;

    @BeforeEach
    void setup() {

        source = new Account();
        source.setId(1L);
        source.setBalance(1000);

        destination = new Account();
        destination.setId(2L);
        destination.setBalance(500);
    }

    @Test
    void shouldThrowExceptionWhenBalanceIsNotEnough() {

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(source));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(destination));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        5000
                )
        );

        verify(accountRepository, never()).save(source);
        verify(accountRepository, never()).save(destination);
    }
}